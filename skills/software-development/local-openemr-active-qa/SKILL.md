---
name: local-openemr-active-qa
description: Actively exercise the user's local Concierge Wellness dashboard + OpenEMR workflow with clearly synthetic patients, create appointments/encounters locally, and verify OpenEMR routes after login.
---

# When to use
Use this when:
- the user wants more than a read-only smoke test for the local OpenEMR project
- the goal is to proactively "play with" the local Concierge Wellness/OpenEMR workflow like a QA user
- a cron job should create/reuse obvious fake patients, create local appointments, and verify chart/encounter navigation
- you need to test realistic local workflow paths without touching production or remote systems

# Scope and safety
- ONLY use the local project at `/Users/gil/Documents/Local EHR`.
- NEVER touch production or remote environments.
- Use only clearly synthetic patients.
- Every synthetic patient must be unmistakably fake: names like `HERMES`, `MOCK`, `AUTO-QA`, chart IDs like `HERMES-QA-YYYYMMDD`, and notes like `DO NOT USE FOR CARE` / `LOCAL ONLY`.
- Prefer reusing a daily synthetic patient instead of creating unlimited records.

# Key local endpoints
Do not assume the default ports. Read `.env` first and derive the live local URLs from:
- `CLINIC_DASHBOARD_PORT` (current observed local value may differ from 9400, e.g. 9401)
- `OPENEMR_HTTP_PORT` (current observed local value may differ from 9301, e.g. 9311)
- `OPENEMR_PORT` for the direct HTTPS OpenEMR container port

Typical derived URLs:
- Dashboard direct: `http://127.0.0.1:${CLINIC_DASHBOARD_PORT}/flow/`
- OpenEMR proxy/login: `http://127.0.0.1:${OPENEMR_HTTP_PORT}`
- OpenEMR login page: `/interface/login/login.php?site=default`

# Important files
- `dashboard/app.py`
- `dashboard/templates/*.html`
- `scripts/openemr-status.sh`
- `scripts/openemr-up.sh`
- `scripts/dashboard_smoke_check.py`
- `scripts/seed_fake_clinic_flow.sh`
- `docker-compose.openemr.yml`
- `.env`

# Recommended workflow
1. Check stack status:
   ```sh
   cd "/Users/gil/Documents/Local EHR"
   ./scripts/openemr-status.sh
   ```
2. Read `.env` and derive the actual local ports before running any browser or HTTP checks.
3. If `clinic_dashboard` or `openemr` is down, start the stack:
   ```sh
   ./scripts/openemr-up.sh
   ```
4. Optionally run the existing read-only baseline first, but override the base URLs to match `.env` instead of relying on the script defaults:
   ```sh
   CLINIC_FLOW_BASE="http://127.0.0.1:${CLINIC_DASHBOARD_PORT}" \
   OPENEMR_HTTP_BASE="http://127.0.0.1:${OPENEMR_HTTP_PORT}" \
   python3 scripts/dashboard_smoke_check.py
   ```
5. Create or reuse a daily synthetic patient in the local DB.
5. Use the dashboard to create a same-day appointment for that patient.
6. Open the patient detail page and Rx handoff page.
7. Trigger the dashboard encounter creation route.
8. Verify the resulting OpenEMR chart/encounter/calendar/new-patient/eRx pages return 200 after local login.
9. If a bug is found and it is low-risk/local, fix it, rebuild/restart as needed, and rerun the failing workflow.

# Reuse/create a daily synthetic patient
A good reusable pattern is one synthetic patient per day:
- chart ID: `HERMES-QA-YYYYMMDD`
- first name: `HERMES`
- last name: `MOCK`
- middle name: `AUTO-QA`
- DOB: `1970-01-01`
- phone/email/address obviously fake
- `billing_note`: `DO NOT USE FOR CARE. Synthetic mock patient for Hermes local QA on YYYY-MM-DD`
- `genericname1/genericval1` or similar field storing `LOCAL ONLY` / synthetic QA marker

Example SQL pattern (run against LOCAL mysql container only):
```sh
set -a && . ./.env && set +a
qa_date=$(TZ=Pacific/Honolulu date +%F)
qa_compact=$(TZ=Pacific/Honolulu date +%Y%m%d)
docker compose -f docker-compose.openemr.yml exec -T mysql mariadb -u root -p"$MYSQL_ROOT_PASSWORD" "$MYSQL_DATABASE" -e "
SET @pubpid := 'HERMES-QA-${qa_compact}';
SET @existing := (SELECT pid FROM patient_data WHERE pubpid = @pubpid LIMIT 1);
SET @next_pid := (SELECT COALESCE(MAX(pid),0)+1 FROM patient_data);
SET @pid := COALESCE(@existing, @next_pid);
INSERT INTO patient_data (
  pid, uuid, pubpid, title, language, financial, fname, lname, mname, DOB,
  street, postal_code, city, state, country_code, drivers_license, ss,
  phone_home, phone_biz, phone_contact, phone_cell, pharmacy_id, status,
  contact_relationship, date, sex, referrer, referrerID, email, email_direct,
  ethnoracial, race, ethnicity, religion, interpretter, migrantseasonal,
  family_size, monthly_income, homeless, genericname1, genericval1,
  genericname2, genericval2, hipaa_mail, hipaa_voice, hipaa_notice,
  hipaa_message, hipaa_allowsms, hipaa_allowemail, squad, referral_source,
  billing_note, usertext1, usertext2, usertext3, usertext4,
  cmsportal_login, county, deceased_reason
)
SELECT
  @pid, UNHEX(REPLACE(UUID(), '-', '')), @pubpid, '', 'English', '', 'HERMES', 'MOCK', 'AUTO-QA', '1970-01-01',
  '500 Synthetic Test Ave', '96814', 'Honolulu', 'HI', 'US', '', '',
  '808-555-4242', '', '', '808-555-4242', 0, 'inactive',
  '', NOW(), 'Other', '', '', CONCAT('hermes-auto-qa-', @pubpid, '@example.test'), '',
  '', '', '', '', '', '',
  '', '', '', 'qa_tag', CONCAT('Synthetic QA patient created ', '${qa_date}', ' LOCAL ONLY'),
  'qa_owner', 'HERMES', 'YES', 'YES', 'YES',
  'SMS', 'NO', 'NO', '', 'LOCAL QA',
  CONCAT('DO NOT USE FOR CARE. Synthetic mock patient for Hermes local QA on ', '${qa_date}'), 'MOCK', 'HERMES', '${qa_date}', 'LOCAL_ONLY',
  '', '', ''
WHERE @existing IS NULL;
SELECT pid,pubpid,fname,lname,DOB,billing_note,genericval1 FROM patient_data WHERE pid=@pid;
"
```

# Browser workflow details
From the dashboard at `http://127.0.0.1:9400/flow/`:
- Use the schedule form to create a same-day appointment for the synthetic patient.
- Use unmistakable synthetic text in title/room/notes, e.g.:
  - title: `HERMES AUTO QA visit YYYY-MM-DD`
  - room: `LOCAL QA`
  - notes: `Synthetic workflow appointment created by Hermes on YYYY-MM-DD. LOCAL ONLY. MOCK PATIENT.`
- Verify the page refreshes and shows:
  - updated totals / Next Up
  - appointment card visible
  - `Open Chart` action
  - `Open Encounter` action (or an encounter-creation path that results in an encounter link)
- Open the patient detail page.

Practical browser automation note:
- On the schedule card, nested links may not always navigate cleanly through the accessibility snapshot.
- If clicking a nested action like `Review Rx Handoff` is flaky, fall back to evaluating the anchor `href` in-page and setting `window.location.href` directly.
- Verify sections render:
  - appointments
  - documents
  - medications
  - send Rx
  - lab orders
- Open `/flow/patients/<pid>/rx` and verify the Rx handoff page loads.
- Open the Health Gorilla page and use `?test=1` or the `Test Connection` link to verify missing credentials degrade gracefully instead of crashing.

# Encounter creation verification
The dashboard route to create/reuse an encounter is:
- `POST /flow/appointments/<eid>/encounter`

Useful verification pattern:
1. Identify the local appointment `pc_eid` for the synthetic patient.
2. POST to the encounter route.
3. Confirm the redirect points to:
   - `/interface/patient_file/encounter/encounter_top.php?site=default&set_pid=<pid>&set_encounter=<encounter>`
4. Confirm DB rows exist in:
   - `clinic_flow_appointment_encounters`
   - `form_encounter`

Important schema notes discovered in practice:
- `clinic_flow_appointment_encounters` uses the column `pc_eid`, not `appointment_eid`.
- `clinic_flow_appointment_encounters` has `pc_eid` as its primary key; it does **not** have an auto-increment `id` column.
- Query with `WHERE pc_eid = <eid>` when verifying encounter linkage, and do not `ORDER BY id` on this table.

Example check:
```sh
python3 - <<'PY'
import requests
r=requests.post('http://127.0.0.1:9400/flow/appointments/936/encounter', allow_redirects=False, timeout=20)
print(r.status_code)
print(r.headers.get('Location'))
PY
```

# OpenEMR login verification: use requests/session if browser login is unreliable
Important experiential finding:
- Browser automation may not preserve the local OpenEMR login flow reliably through Browserbase/cross-origin navigation.
- When browser-driven verification gets bounced back to the login page, use a local `requests.Session()` login against the local proxy to verify that the downstream OpenEMR URLs themselves work.
- This is often more reliable for automated QA of the local stack.

Example login + page verification:
```sh
python3 - <<'PY'
import os, requests, re
for line in open('.env'):
    if '=' in line and not line.startswith('#'):
        k,v=line.strip().split('=',1)
        os.environ[k]=v
base='http://127.0.0.1:9301'
s=requests.Session()
s.get(base+'/interface/login/login.php?site=default', timeout=20)
s.post(base+'/interface/main/main_screen.php?auth=login&site=default', data={
    'new_login_session_management':'1',
    'languageChoice':'1',
    'authUser':os.environ['OPENEMR_ADMIN_USER'],
    'clearPass':os.environ['OPENEMR_ADMIN_PASSWORD'],
}, allow_redirects=True, timeout=20)
for name,url in [
    ('chart', base+'/interface/patient_file/summary/demographics.php?site=default&set_pid=318'),
    ('encounter', base+'/interface/patient_file/encounter/encounter_top.php?site=default&set_pid=318&set_encounter=933'),
    ('calendar', base+'/interface/main/calendar/index.php?site=default'),
    ('new_patient', base+'/interface/new/new.php?site=default'),
    ('erx_module', base+'/interface/modules/zend_modules/public/?site=default'),
]:
    r=s.get(url, allow_redirects=True, timeout=20)
    print(name, r.status_code, r.url, 'login_page', 'OpenEMR Login' in r.text)
PY
```

# Low-risk fixes to consider
Safe automatic fixes include:
- broken dashboard/OpenEMR URL generation in `dashboard/app.py`
- template links in `dashboard/templates/*.html`
- local container startup/config issues
- dashboard-only routing issues
- missing/incorrect `clinic_dashboard` environment wiring for local ports
- needing a `clinic_dashboard` rebuild after Python/template or compose env changes:
  ```sh
  docker compose -f docker-compose.openemr.yml up -d --build clinic_dashboard
  ```

Important practical finding:
- If the dashboard emits OpenEMR links with the wrong port (for example `localhost:9301` while `.env` says `OPENEMR_HTTP_PORT=9311`), fix the compose environment so `clinic_dashboard` receives:
  ```yaml
  OPENEMR_HTTP_BASE_URL: ${OPENEMR_HTTP_BASE_URL:-http://localhost:${OPENEMR_HTTP_PORT:-9301}}
  ```
- If the Health Gorilla page shows a callback URL with the wrong dashboard port (for example `9400` while `.env` says `CLINIC_DASHBOARD_PORT=9401`), fix the compose environment default to:
  ```yaml
  HEALTH_GORILLA_CALLBACK_URL: ${HEALTH_GORILLA_CALLBACK_URL:-http://localhost:${CLINIC_DASHBOARD_PORT:-9400}/flow/integrations/health-gorilla/callback}
  ```
- After either compose change, rebuild/restart `clinic_dashboard` and verify the rendered links in-browser.

# Retry guidance
- If browser navigation reports a one-off `Internal Server Error`, verify with:
  1. dashboard container logs
  2. a direct local HTTP request via `requests`
  3. a browser retry
- A transient Gunicorn worker timeout may self-recover after worker restart. Do not patch code unless the error is reproducible.
- For raw OpenEMR URLs reached from Browserbase/browser automation, unauthenticated redirects back to the login page are common and are not by themselves proof of a broken route. Verify the route with a local authenticated `requests.Session()` before treating it as a defect.
- It is useful to exercise the appointment status buttons on the synthetic appointment (for example `Scheduled -> Confirmed -> Scheduled`) to confirm the POST route works, while leaving the environment tidy.
- Browser-driven OpenEMR login can work end-to-end on this local stack; when it does, explicitly verify at least one in-browser OpenEMR page such as the patient dashboard/demographics page and the encounter page, not just the top-level tabs shell.
- If OpenEMR browser/server logs show calendar warnings like `Trying to access array offset on false` in `interface/main/calendar/modules/PostCalendar/pnuserapi.php` but the calendar and downstream patient/encounter pages still return 200 and render, record them as warnings needing attention rather than failing the entire QA run.

# What to report back
Include:
- overall status: `PASS` / `PASS WITH FIXES` / `FAIL`
- whether the stack had to be started
- mock patient(s) used/created
- exact workflows exercised
- errors found
- fixes applied
- post-fix verification results
- anything still needing human attention

# Pitfalls
- The existing `local-openemr-dashboard-smoke-check` skill is read-only; use this skill instead when mutation testing is desired.
- Avoid creating many fake patients; prefer a daily reusable `HERMES-QA-YYYYMMDD` patient.
- Browserbase/browser automation may fail to stay logged into OpenEMR even when the local OpenEMR session is valid; verify with local HTTP session before concluding a route is broken.
- Health Gorilla may be intentionally unconfigured locally; treat a clear `Not Ready` message as a pass for graceful handling, not a failure of the dashboard itself.
