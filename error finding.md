# End-to-End Testing Report

**Project:** AI-Powered CRM and Outreach Automation Platform
**Test date:** 2027-01-01
**Environment:** Windows, local Vite development server, local FastAPI development server
**Browser:** Playwright Chromium

## 1. Setup

The repository setup instructions in `README.md` were followed:

- Frontend dependencies were already installed.
- Backend dependencies were available in `.venv`.
- The frontend started successfully with `npm run dev -- --host 127.0.0.1`.
- The frontend was available at `http://127.0.0.1:5173` and `http://localhost:5173`.
- The backend started successfully with:
  `.\.venv\Scripts\python.exe -m uvicorn backend.app.main:app --host 127.0.0.1 --port 8000`
- Backend health was verified at `http://127.0.0.1:8000/api/v1/health` and returned HTTP 200.

## 2. Testing Summary

| Area | Result |
|---|---|
| Backend health | Pass |
| Frontend startup/build | Pass |
| Login and demo-user fallback | Mostly pass |
| Role-based navigation | Pass |
| Lead pipeline table and Kanban controls | Partial: no leads were displayed |
| Enrichment queue, confirmation, enrichment action | Pass |
| Enrichment history | Pass |
| Campaign approval | Partial: approval works, campaign GET and revocation issues exist |
| Campaign outcomes | Partial: provider metrics remain unavailable |
| System health and source filters | Pass |
| Error Center and detail modal | Pass |
| Admin user table and create-user flow | Pass |
| UI Kitchen Sink and modal | Pass |
| Unknown route handling | Pass |
| Frontend automated tests | 134/134 pass |
| Backend automated tests | 346 pass, 4 skipped, 1 fail |
| AI automated tests | 229/229 pass |
| Complete pytest suite | 654 pass, 48 skipped, 1 fail |
| Frontend production build | Pass |

## 3. Findings

### EF-01 — Medium: CORS blocks login and API calls when the frontend uses `127.0.0.1`

**Observed behavior**

When the application is opened at `http://127.0.0.1:5173/login`, login calls to `http://localhost:8000/api/v1/auth/login` are blocked by CORS. The browser displays `Failed to fetch`.

**Reproduce**

1. Start the frontend with `npm run dev -- --host 127.0.0.1`.
2. Open `http://127.0.0.1:5173/login`.
3. Enter any credentials and submit **Sign In**.
4. Inspect the browser console/network log.

**Expected**

The configured frontend origin should be accepted consistently by the backend, or the frontend should use a backend origin that matches the configured CORS allowlist.

**Evidence**

- Console: `Access to fetch at 'http://localhost:8000/api/v1/auth/login' from origin 'http://127.0.0.1:5173' has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present`.
- Network: `POST http://localhost:8000/api/v1/auth/login => FAILED net::ERR_FAILED`.
- Screenshot: [Login page](docs/Screenshots/Admin%20Login.png)

### EF-02 — Medium: Campaign approval page triggers blocked campaign API requests

**Observed behavior**

The approval page renders, and the approval POST succeeds, but campaign loading requests are blocked when the page is hosted on `http://localhost:5173`.

**Reproduce**

1. Sign in as Admin.
2. Open **Campaign Manager**.
3. Open **Open Campaign Approval Screen**.
4. Inspect browser console/network activity.

**Observed evidence**

- `GET http://localhost:8000/api/v1/campaigns` is blocked by CORS.
- Console reports no `Access-Control-Allow-Origin` header.
- `POST http://localhost:8000/api/v1/approvals` returned 200 and displayed the locked state.

**Screenshot / evidence**

- [Campaign approval page](docs/Screenshots/01-approval-screen.png)
- [Approved locked state](docs/Screenshots/04-approved-locked-state.png)

### EF-03 — High: Campaign approval cannot be revoked

**Observed behavior**

After approving and locking a campaign message, clicking **Revoke Approval** displays: `Backend Revocation Endpoint Not Implemented (FE-23 Blocker)`.

**Reproduce**

1. Open `/campaigns/approval`.
2. Use the valid scenario.
3. Click **Approve & Lock Message**.
4. Click **Revoke Approval**.

**Expected**

An authorized server-side revocation operation should be available and should change the approval state.

**Actual**

The UI is permanently locked in the client session and reports that `DELETE /approvals/:id` is not exposed in the contract.

**Screenshot**

- [Approved locked state](docs/Screenshots/04-approved-locked-state.png)

### EF-04 — Medium: Campaign Outcomes has no provider metrics

**Observed behavior**

The Outcomes dashboard displays `Metrics pending — provider data unavailable`, `--` for all delivery metrics, and `Provider event data unavailable`.

**Reproduce**

1. Sign in as Admin.
2. Open `/campaigns/outcomes`.
3. Inspect summary cards, performance metrics, table, and event stream.

**Expected**

Provider-backed campaign metrics and event data should be shown when providers are configured.

**Actual**

The dashboard only displays unavailable placeholders and an empty event stream.

**Screenshot**

- [Campaign manager page](docs/4.Campaign%20manager-Admin.png)

### EF-05 — Medium: Lead pipeline displays no leads in both table and Kanban views

**Observed behavior**

The Lead Pipeline displays `No leads match your criteria` in table view and `No leads` in every Kanban status column.

**Reproduce**

1. Sign in as Admin.
2. Open `/pipeline`.
3. Keep default filters unchanged.
4. Switch from **Table** to **Kanban**.

**Expected**

Default pipeline filters should display available mock/demo lead records.

**Actual**

Both views contain zero leads, despite the Enrichment Queue containing eight records.

**Screenshot**

- [Lead pipeline](docs/1.Lead%20pipeline-Admin.png)

### EF-06 — Low: React Router emits two future-flag warnings

**Observed behavior**

Every page load emits React Router v7 future-flag warnings in the browser console.

**Console messages**

- `React Router Future Flag Warning: React Router will begin wrapping state updates in React.startTransition in v7.`
- `React Router Future Flag Warning: Relative route resolution within Splat routes is changing in v7.`

**Screenshot / log**

Browser console log; no application crash or functional failure was observed.

### EF-07 — Low: Placeholder pages remain for several navigation routes

**Observed behavior**

The following routes render task placeholders rather than usable product screens:

- `/my-leads`
- `/campaigns`
- `/suppression`

**Reproduce**

Open each route from the sidebar or directly through the address bar.

**Actual**

Each page identifies a task/requirement but provides no working list, form, or management controls.

**Screenshots**

- [My Leads](docs/2.Myleads%20-Admin.png)
- [Suppression List](docs/5.Suppression%20List-Admin.png)

### EF-08 — High: Backend scraper-ingest size validation test fails

**Observed behavior**

The complete suite and backend suite report one failure:

```text
backend/tests/test_scraper_ingest.py::test_over_200_is_400
assert 401 == 400
```

**Reproduce**

```powershell
Set-Location C:\UPTOSKILLS
.\.venv\Scripts\python.exe -m pytest backend/tests/test_scraper_ingest.py::test_over_200_is_400 -q
```

**Expected**

A request containing more than 200 items should return HTTP 400 for payload size validation.

**Actual**

The request is rejected first by authentication and returns HTTP 401.

**Evidence**

The test suite logged:

```text
POST http://testserver/api/v1/webhooks/scraper-ingest "HTTP/1.1 401 Unauthorized"
```

## 4. Automated Test Evidence

### Frontend

```text
Test Files 13 passed (13)
Tests      134 passed (134)
npm run build: passed
```

### Backend

```text
346 passed
4 skipped
1 failed
```

The only backend failure is EF-08.

### AI

```text
229 passed
```

### Complete pytest suite

```text
654 passed
48 skipped
1 failed
```

The complete-suite failure is the same scraper-ingest validation failure described in EF-08.

## 5. Pages and Buttons Tested

Tested admin navigation and flows:

- Login quick demo buttons
- Sign Out
- Lead Pipeline: Table, Kanban, filters, source checkboxes, experience controls, Clear All Filters
- Enrichment Queue: refresh, row selection, provider selection, confirmation modal, confirm enrichment
- Enrichment History: table and pagination controls
- Campaign Manager: approval link and outcomes link
- Campaign Approval: scenario selection, subject/body preview, checklist, approval, lock, revoke action
- Suppression List
- System Health: refresh, auto-refresh control, source filters
- Error Center: filters, view-details modal, close, resolution/replay controls
- Admin Settings: create user, table, role selectors, account switches
- UI Kitchen Sink: component controls and modal
- Unknown route: 404 display

Role restrictions were also checked with the **Researcher** demo login. The researcher sidebar omitted Campaign Manager, Suppression List, System Health, Error Center, and Admin Settings.
