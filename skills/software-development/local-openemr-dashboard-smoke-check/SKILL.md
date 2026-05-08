---
name: local-openemr-dashboard-smoke-check
description: Verify the user's local OpenEMR + Concierge Wellness dashboard is up, linked correctly, and all major dashboard/OpenEMR links still work via a read-only smoke test.
---

# When to use
Use this when:
- the user asks to "train" or check their local OpenEMR every day
- the user wants to verify the Concierge Wellness dashboard works with backend OpenEMR
- dashboard links/buttons may be broken
- you need a safe daily health check without mutating patient data

If the user explicitly wants a DrChrono-like active QA run that creates/reuses mock patients and exercises workflows, do NOT use this skill for the main workflow. Switch to `local-openemr-active-qa` instead.

# Project location
- `/Users/gil/Documents/Local EHR`

Key files:
- `dashboard/app.py`
- `dashboard/templates/base.html`
- `dashboard/templates/erx_status.html`
- `scripts/openemr-up.sh`
- `scripts/openemr-status.sh`
- `scripts/dashboard_smoke_check.py`
- `docker-compose.openemr.yml`
- `Makefile`

# Core findings to remember
- The local stack exposes:
  - dashboard directly at `http://127.0.0.1:9400/flow/`
  - OpenEMR HTTP proxy at `http://127.0.0.1:9301`
  - proxied dashboard also at `http://127.0.0.1:9301/flow/`
- Prefer read-only verification. Do not submit forms that create/update patient data during routine checks.
- A reliable approach is to probe pages with GET, links with GET, and form endpoints with `OPTIONS` only.
- Broken links were previously caused by mixed relative/absolute OpenEMR URLs. Centralize URL generation in `dashboard/app.py`.
- Important helper pattern in `dashboard/app.py`:
  - define `OPENEMR_DEFAULT_BASE_URL`
  - define `openemr_base_url()` and `openemr_url(path)`
  - use helper functions for home/chart/calendar/encounter/eRx destinations
  - expose `openemr_home_url` via `@app.context_processor`

# Known good fixes
If smoke testing shows dashboard links opening under port 9400 with `/interface/...` paths and returning 404, check these first:
1. `dashboard/templates/base.html`
   - "OpenEMR" nav link should use `{{ openemr_home_url() }}`
2. `dashboard/templates/erx_status.html`
   - both "Open OpenEMR" links should use `{{ openemr_home_url() }}`
3. `dashboard/app.py`
   - `erx_destination_url()` should fall back to `openemr_url("/interface/modules/zend_modules/public/?site=default")`
   - `open_patient_rx()` should redirect to `erx_destination_url()`
   - chart/new patient/calendar/encounter URLs should all be built with `openemr_url(...)`

# Daily verification workflow
1. Check stack status:
   - `./scripts/openemr-status.sh`
2. If services are down, start them:
   - `./scripts/openemr-up.sh`
3. Run the smoke check:
   - `scripts/dashboard_smoke_check.py`
   - or `make smoke`
4. Confirm the script reports:
   - page count
   - link count
   - form count
   - no failures
   - `/flow/` works on both 9400 and 9301

# Smoke test behavior
`scripts/dashboard_smoke_check.py` should:
- verify these seed pages load:
  - `/flow/`
  - `/flow/patients`
  - `/flow/integrations/erx`
  - `/flow/integrations/health-gorilla`
  - `/flow/health`
  - proxied `/flow/` on port 9301
  - OpenEMR root `/` on port 9301
- discover internal links from those pages
- load a few representative patient detail pages
- verify representative OpenEMR chart/encounter links
- probe form endpoints with `OPTIONS` only
- exit nonzero if any page/link/form endpoint fails

# Useful commands
```sh
cd "/Users/gil/Documents/Local EHR"
./scripts/openemr-status.sh
./scripts/openemr-up.sh
scripts/dashboard_smoke_check.py
make smoke
```

To rebuild the dashboard container after Python/template changes:
```sh
docker compose -f docker-compose.openemr.yml up -d --build clinic_dashboard
```

# Cron pattern
A good recurring cron prompt is:
- check status
- start stack if needed
- run `scripts/dashboard_smoke_check.py`
- report plain-text pass/fail summary back to the chat
- do not mutate patient data
- do not schedule more jobs

# Verification checklist
- `scripts/openemr-status.sh` shows `clinic_dashboard`, `local_proxy`, `mysql`, and `openemr` up
- `scripts/dashboard_smoke_check.py` exits 0
- `/flow/` loads on both `9400` and `9301`
- no broken `/interface/...` links routed incorrectly through port `9400`
- OpenEMR nav/eRx links open on the OpenEMR base URL, not the dashboard base URL

# Pitfalls
- Relative `/interface/...` links inside dashboard templates can resolve against port `9400` and 404.
- Do not use POST smoke tests against live data unless the user explicitly wants mutation testing.
- The patients page can contain many links; sample representative patient pages instead of crawling everything.
- If the stack is healthy but the dashboard changes are not visible, rebuild `clinic_dashboard`.
