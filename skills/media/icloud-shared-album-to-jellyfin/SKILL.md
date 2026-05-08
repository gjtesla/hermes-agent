---
name: icloud-shared-album-to-jellyfin
description: Download all photos/videos from a public iCloud shared album and place them into a Jellyfin-friendly local folder, including extracting expiring asset URLs from the Apple shared album web app.
version: 1.0.0
author: Hermes
license: MIT
---

# iCloud shared album to Jellyfin

Use this when the user sends a public iCloud shared album URL and wants the media downloaded into a local folder structure that Jellyfin can scan.

## When to use

- User shares `https://www.icloud.com/sharedalbum/...`
- User wants all photos/videos downloaded locally
- User wants videos placed somewhere Jellyfin can read
- The album is viewable in the browser but there is no obvious bulk-download control through Hermes tools

## Core finding

The public iCloud shared album page exposes album assets through the page's internal `Photos` JavaScript object. You can extract expiring direct asset URLs from the live browser page and then download the files with `requests` from terminal.

This is much more reliable than trying to scrape thumbnails or guess media URLs.

## Workflow

1. Open the shared album in the browser.
2. Confirm the page loaded and note counts like `Saydie posted 20 photos` / `21 videos`.
3. Use `browser_console` to access `Photos.sortedPhotosController.photos`.
4. For each asset, call `Photos.getUrlsForSingleAssetRecord(...)` to force the page to populate fresh media URLs.
5. Build a manifest containing:
   - media type (`photo` or `video`)
   - `dateCreated`
   - `photoGuid`
   - extension
   - best direct download URL
6. Save the manifest locally.
7. Download the files with a local Python `requests` script into the target Jellyfin folder.
8. If some downloads return `400 Bad Request`, regenerate fresh URLs for the failed `photoGuid`s by re-running the browser extraction and retry only those failed items.
9. Verify photo/video counts in the destination folder.

## Browser extraction pattern

After `browser_navigate(url=shared_album_url)`, extract fresh URLs with `browser_console(expression=...)`.

Use this pattern to build a manifest string:

```javascript
Promise.all((Photos.sortedPhotosController.photos||[]).map(p=>new Promise(resolve=>{
  Photos.getUrlsForSingleAssetRecord(
    p,
    ()=>{
      let mediaType = p.mediaAssetType || 'photo';
      let dateCreated = p.dateCreated;
      let photoGuid = p.photoGuid;
      let url = null;
      let ext = null;

      if (mediaType === 'video') {
        let vd = Object.values(p.videoDerivatives || {}).sort((a,b)=>(b.width||0)-(a.width||0))[0] || {};
        url = (vd.urls && vd.urls[0]) || (vd.urlSet && vd.urlSet.urls && vd.urlSet.urls[0]) || vd.url || null;
        ext = 'mp4';
      } else {
        let d = Object.values(p.derivatives || {}).sort((a,b)=>(b.width||0)-(a.width||0))[0] || {};
        url = (d.urls && d.urls[0]) || (d.urlSet && d.urlSet.urls && d.urlSet.urls[0]) || d.url || null;
        let m = (url||'').match(/\.([A-Za-z0-9]+)(?:\?|$)/);
        ext = m ? m[1].toLowerCase() : 'jpg';
      }

      resolve([mediaType, dateCreated, photoGuid, ext, url].join('|'));
    },
    ()=>resolve(['ERR', p.dateCreated, p.photoGuid, '', ''].join('|')),
    null,
    p.mediaAssetType === 'video'
  );
}))).then(lines => lines.join('\n'))
```

Important findings:
- `Photos` may disappear if the browser session navigates away or resets to `about:blank`; re-open the album URL if needed.
- Some initial extracted URLs can expire while you are downloading a long album.
- Re-running `Photos.getUrlsForSingleAssetRecord(...)` for only the failed `photoGuid`s refreshes those URLs.

## Save manifest locally

Write the extracted string to a file such as:

- `/Users/gil/.hermes/cache/documents/icloud_album_manifest.txt`
- optional retry subset: `/Users/gil/.hermes/cache/documents/icloud_album_failed_manifest.txt`

## Download script pattern

Use local Python in `terminal`, not browser download automation.

```bash
python3 - <<'PY'
from pathlib import Path
from urllib.parse import urlparse
from datetime import datetime
import requests, re

manifest = Path('/absolute/path/to/icloud_album_manifest.txt')
base = Path('/target/base/folder')
photos_dir = base / 'Photos'
videos_dir = base / 'Videos'
photos_dir.mkdir(parents=True, exist_ok=True)
videos_dir.mkdir(parents=True, exist_ok=True)

session = requests.Session()
session.headers.update({'User-Agent': 'Mozilla/5.0'})

for line in manifest.read_text().splitlines():
    if not line.strip():
        continue
    mediaType, dateCreated, guid, ext, url = line.split('|', 4)
    dt = datetime.fromtimestamp(int(dateCreated)/1000)
    stamp = dt.strftime('%Y-%m-%d_%H-%M-%S')
    orig = Path(urlparse(url).path).name
    if not re.search(r'\.[A-Za-z0-9]+$', orig):
        orig = f'{guid}.{ext or "bin"}'
    outname = f'{stamp}_{orig}'
    outdir = videos_dir if mediaType == 'video' else photos_dir
    outpath = outdir / outname
    if outpath.exists() and outpath.stat().st_size > 0:
        print('SKIP', outpath.name)
        continue
    r = session.get(url, timeout=120)
    r.raise_for_status()
    outpath.write_bytes(r.content)
    print('DOWNLOADED', outpath)
PY
```

## Retry failed items

If some downloads fail with `400 Client Error: Bad Request`:

1. Save those failed manifest lines into a smaller failed-manifest file.
2. Re-open the shared album page if needed.
3. Re-run the browser extraction for just those `photoGuid`s to get fresh URLs.
4. Overwrite the failed-manifest file with the refreshed lines.
5. Re-run the same Python downloader against only the failed-manifest file.

This worked for album items that failed the first pass because their iCloud URLs expired before the terminal downloader reached them.

## Jellyfin destination pattern

A practical Jellyfin-friendly layout that worked:

- `/Users/gil/Jellyfin Sources/Courses/Medical Aesthetics/Gilbert/<Album Name>/Photos`
- `/Users/gil/Jellyfin Sources/Courses/Medical Aesthetics/Gilbert/<Album Name>/Videos`

Example:

- `/Users/gil/Jellyfin Sources/Courses/Medical Aesthetics/Gilbert/Gil vids and photos by Saydie Frondozo/Photos`
- `/Users/gil/Jellyfin Sources/Courses/Medical Aesthetics/Gilbert/Gil vids and photos by Saydie Frondozo/Videos`

## Verification

Check counts after download:

```bash
python3 - <<'PY'
from pathlib import Path
base = Path('/target/base/folder')
photos = list((base/'Photos').glob('*'))
videos = list((base/'Videos').glob('*'))
print('PHOTOS', len(photos))
print('VIDEOS', len(videos))
print('SAMPLE_PHOTO', photos[0].name if photos else None)
print('SAMPLE_VIDEO', videos[0].name if videos else None)
PY
```

## Real-world result

A public album with:
- 20 photos
- 21 videos

was successfully downloaded into a local Jellyfin source path using this method, after a second-pass URL refresh for the items that initially returned `400 Bad Request`.

## Pitfalls

- Do not assume the thumbnail `img.src` is enough for full download; use the `Photos` internals.
- Do not assume the first manifest will stay valid for the full batch; iCloud URLs expire.
- Browser sessions can reset to `about:blank`; just reopen the album URL.
- Some album items are videos even though the page snapshot only shows the album summary; rely on `mediaAssetType`.
- Keep filenames timestamped to avoid collisions.
