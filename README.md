# Sip & Rate

An English coffee-review application for INT1059 Assessments 2 and 3. Built on the lecturer's React + PHP + MariaDB starter and adapted to the team's Sip & Rate Figma design.

## Final source version — 29 November 2026

**Use [main](https://github.com/mingshenyap666-hub/sip-and-rate-a2/tree/main) for the accepted A3 source and final submission.** The deployed branch, `fix/discover-suburb-loading`, was merged into `main` through [PR #2](https://github.com/mingshenyap666-hub/sip-and-rate-a2/pull/2). Merge commit: `c2ba7644d3babdd6f5e065ccb2dd282d7f9607d5`.

Ming Shen confirmed that the team's testing and changes were complete and authorised the merge on 29 November. Before merging, the source matched reviewed head `f2c4245469be4472cb50ef4648c0bf9e9b0f99e9`; `npm run build:hosting` (TypeScript, Vite and hosting packaging), `npm run lint`, and `git diff --check` passed. GitHub reported the pull request as mergeable with no conflicts.

The live website remains [sipratemingshen26.alwaysdata.net](https://sipratemingshen26.alwaysdata.net/), running the application deployed from `fix/discover-suburb-loading` on 23 November. This merge and README update did not redeploy the host, switch its checkout, import SQL or change live data. The merged application code is the same as that deployed branch.

The dated entries below are historical development and verification records. Their pending-review statements describe those earlier checkpoints; team acceptance and this merge are recorded above. The full API/browser suite was not rerun for the merge, and no additional technical test results are implied by the team's acceptance. Assessment upload is a separate step.

## Historical deployment update — 23 November 2026

The `fix/discover-suburb-loading` branch contains the team's navigation and loading fixes and is **deployed** at [sipratemingshen26.alwaysdata.net](https://sipratemingshen26.alwaysdata.net/). It built on the A3 branch; at that checkpoint, `main` remained unchanged pending team review.

- Replaced the decorative Discover arrow/link with an actual React Bootstrap dropdown: All cafés and Browse by suburb. Suburb names are loaded from the existing café API, deduplicated and sorted.
- Selecting a suburb opens a shareable `/cafes?suburb=...` URL and filters the complete API result by exact suburb. Search and coffee-style changes retain the suburb; Clear filters and All cafés reset it. No PHP or database migration is required. If API pagination is introduced later, move this filtering to the server.
- Displayed “Brewing something good…” while results load. Result counts now appear only after a successful response; failed requests display an error rather than a misleading zero count.
- Added responsive dropdown styling and kept React Bootstrap's keyboard and outside-click handling.
- Validation: TypeScript/Vite production build, hosting packaging and Oxlint passed. On the live website, checked the eight sorted suburb options, Fitzroy returning Little Ritual Coffee, search retaining the selected suburb, combined search/style/suburb filters, a genuine empty result, Clear filters restoring all eight cafés, browser Back/Forward, Enter/Escape and outside-click menu dismissal. Observed the new loading message during a real request. Checked menu display and suburb selection at a 390 px viewport. These focused checks do not replace independent team acceptance.

Deployment: built locally, uploaded the frontend archive through SSH and verified its SHA-256 checksum. Backed up the previous `index.html` outside the public directory, copied new assets first, then atomically replaced `index.html`. Preserved old assets, the database, private `.env` and PHP backend. Switched the server source checkout to `fix/discover-suburb-loading`. No database import or migration was run. Remaining checks: physical mobile/touch devices, other browsers, complete keyboard navigation, controlled slow-network/API-error cases and independent team acceptance. At this checkpoint, the final merge was awaiting team review; see the 29 November update above.

## Historical status — 23 November 2026

This README records the development work prepared by Ming Shen, explains how teammates can run the current version, and separates completed deployment from the team's remaining acceptance and submission work.

**Live testing website: [sipratemingshen26.alwaysdata.net](https://sipratemingshen26.alwaysdata.net/).** Teammates can register their own test accounts directly in a browser; no installation is required.

| Item | Current status |
| --- | --- |
| A3 implementation | Base in `feat/a3-account-deployment`; deployed fixes in `fix/discover-suburb-loading` |
| Merge into `main` | **Not merged.** Keep A3 separate until team review is complete. |
| Public website | **Deployed on Alwaysdata Free**, with PHP 8.4, MariaDB 11.8 and HTTPS |
| Backend integration | **140 assertions passed** against real PHP and MariaDB |
| Browser checks | Hosted registration, session persistence, favourites and review create/edit/delete checked; independent team acceptance remains open |
| Deployment files | PHP-hosting package deployed; production Docker remains a prepared alternative |
| Assessment submission | Report, live demonstration/code viva and final submission still require team preparation |

The [deployed branch](https://github.com/mingshenyap666-hub/sip-and-rate-a2/tree/fix/discover-suburb-loading) preserves the 23 November checkpoint, including the original A3 work and Discover/loading fixes. At that time, team review and the final merge were pending. **For the accepted source after the 29 November merge, use `main`.**

## Development work completed, step by step

### 1. Establish the project and design

Started from the lecturer's repository and retained its Git history and React + PHP + MariaDB stack. Prepared the initial Sip & Rate Figma mockup and used the team's design to guide the English interface, colours, typography, coffee imagery and page layout. The original lecturer README and schema remain in `docs/` for attribution and comparison.

### 2. Build the React pages

Implemented Home/Discover, café details, registration/login, My Account, Favourites and the review editor in `src/views/`. Added shared navigation, café cards, status messages and buttons in `src/components/`, plus responsive rules in `src/styles.css`. Included loading, error, empty and missing-page states and labelled form controls.

### 3. Prepare the MariaDB database

Adapted the starter schema for accounts, display names, cafés, images, reviews and favourites, with failed-login tracking. Added eight fictional Melbourne cafés and illustrative reviews. Included the schema, seed and combined `database_export/sip_rate.sql` export. The combined file was imported into an empty disposable database to verify it. Real test accounts are not included in the clean submission SQL.

### 4. Connect the interface to PHP and real data

Implemented routes in `backend/api.php`, shared PDO/session helpers in `backend/bootstrap.php`, and the typed React API client in `src/lib/api.ts`. Added search by café name, suburb or bean origin, coffee-style filters, three random Home cards and Shuffle. Detail pages show coffee metadata, prices, reviews and ratings calculated from database records.

### 5. Implement accounts, favourites and reviews

Added registration, login, logout, remembered sessions and display-name updates. Added private saved cafés and review creation, editing and deletion with Coffee, Atmosphere and Service ratings. Reviews and favourites persist in MariaDB. Users can edit/delete only their own reviews, and duplicate reviews for the same user/café are rejected. Implemented input validation, prepared SQL, password hashing, CSRF checks, session handling, ownership checks and failed-login throttling.

### 6. Preserve the team's merged work

Built the A3 update on `main` commit `d257b41`, which includes [PR #1: review-rating display](https://github.com/mingshenyap666-hub/sip-and-rate-a2/pull/1). Retained the teammate's per-review Coffee, Atmosphere and Service score display. This is an existing team contribution, not a new change attributed to Ming Shen in the A3 update.

### 7. Add A3 email and password settings

Added Change email and Change password forms in `src/views/AccountSecurity.tsx`, displayed within My Account, and the corresponding `PUT /api/account/email` and `PUT /api/account/password` routes. Both operations require the current password. Validation rejects duplicate/invalid emails and invalid password changes. Successful changes preserve the account, reviews and favourites, rotate the current session/CSRF token, and invalidate other sessions for that account. No database schema migration is required for this A3 update.

### 8. Prepare deployment files

Added production Apache routing in `public/.htaccess` so React routes can be opened directly or refreshed. Added `npm run build:hosting` and an explicit packaging allowlist in `scripts/package-hosting.mjs` to exclude local credentials. Added the production `Dockerfile`, `compose.production.yaml` and PHP session configuration. Prepared source and hosting ZIPs, and changed the old A2 footer to `INT1059 · Advanced Web · A3`. The PHP-hosting package is now deployed; Docker remains an alternative.

### 9. Run checks and record results

| Check | Executed result |
| --- | --- |
| TypeScript, Vite build, hosting packaging and Oxlint | Passed |
| PHP syntax and clean SQL import | Passed |
| Real HTTP API integration | 140 assertions passed using PHP 8.4.27, Apache and MariaDB 11.8.6 |
| Public browser flows | Checked Home, Shuffle, search, empty results, Cold brew filtering, details, rating display, guest login redirects, required fields and missing-page recovery |
| Narrow public-page layouts | Checked actual pages in 390 px and 768 px frames; no page overflow on the covered pages |

The API suite covers accounts, reviews, favourites, email/password changes, session invalidation, CSRF, ownership and throttling against a real database. These 140 assertions are the pre-deployment result. Hosted checks and the deployment fix are recorded in step 11 below. **Still open:** the full team checklist, email/password form journeys in browsers, keyboard/accessibility checks, physical mobile devices, other browser engines and the configured PHP 8.3/MariaDB 10.11 Docker stack. Passing these checks does not mean all acceptance cases have passed.

See the historical [pre-deployment QA results](docs/QA-RESULTS.md) and updated [verification history](docs/VERIFICATION.md). Teammates should perform the independent acceptance round on the hosted branch.

### 10. Prepare the team handover

Uploaded the A3 implementation, deployment instructions and test results to the A3 branch. Added the [19-case team checklist](docs/TEAM-TESTING.md) with expected results and an issue-report template. Updated this README with the actual live URL and deployment steps so the team can follow the work.

### 11. Deploy the A3 branch and fix the first-visit session issue

1. Registered the hosting account and changed its plan from Small to **Free (EUR 0)**: 1 GB disk, 256 MB RAM and 0.25 CPU. No custom domain was purchased.
2. Created an empty MariaDB 11.8 database and imported the clean SQL: eight fictional cafes and eight seeded reviews.
3. Configured a PHP 8.4 site, set the document root to `~/sip-and-rate/hosting/public_html/`, and enabled Force HTTPS.
4. Cloned `feat/a3-account-deployment` onto the server. Installing build dependencies on the free host was killed, so the production build was completed on the development computer instead.
5. Uploaded the compiled frontend and verified its SHA-256 checksum, then installed the PHP backend and public assets. Source, SQL and private configuration remain outside the web document root.
6. Stored database settings in `~/sip-and-rate/.env` with owner-only permissions and linked `hosting/.env` to `../.env`. Enabled `SECURE_COOKIES=1`.
7. Verified HTTPS health/database access, HTTP-to-HTTPS redirects, direct React routes, secure cookie flags and protection of private files.
8. Found a first-visit registration problem: public cafe requests and `/auth/me` could create competing session cookies. Fixed `backend/api.php` so public reads do not start a session. Protected actions retain CSRF validation. Added regression cases to `scripts/test-api.py`; the three public-cookie checks, session continuity and rejection of missing CSRF all passed on the host.
9. Checked registration, retained login after refresh, saving/unsaving a cafe, and review creation, editing and deletion through the live browser. Temporary review content was removed. The hosted application includes the fix in commit `97e364b`; later documentation/test commits do not require a frontend rebuild.
10. Kept A3 separate from `main`. The website is available for team testing, not yet signed off as the final submission.

### 12. Deploy the Discover dropdown and loading fix

Completed the 23 November update described at the top of this README. The live site now supports Browse by suburb from Discover and shows a loading message before result counts. Deployed only the compiled frontend, kept a rollback copy of the previous index, and checked the live interactions. At that checkpoint, the separate fix branch was the review/deployment branch and had not yet been merged into `main`. The merge was completed on 29 November through PR #2.

## What works

- A live MariaDB collection of eight fictional Melbourne cafés.
- Home displays three randomly selected records; Shuffle requests another selection.
- Search by café name, suburb or bean origin; filter by coffee style and use the Discover dropdown to browse by exact suburb.
- Detail pages with images, descriptions, coffee metadata and calculated ratings.
- Registration, login, logout, remembered sessions, and editable display names, email addresses and passwords.
- Private saved cafés, plus creation, editing and deletion of your own reviews.
- Responsive English UI, loading/error/empty states and accessible form labels.

This is a working application with a real database, not a static Figma export. The café listings, sample prices and sample reviews are fictional educational content. There are no preconfigured public login credentials: register a new test account.

## Get the correct version

For a new checkout:

```sh
git clone --branch main https://github.com/mingshenyap666-hub/sip-and-rate-a2.git
cd sip-and-rate-a2
```

If you already have a checkout, save or commit your own work before switching branches:

```sh
git fetch origin
git switch main
git pull --ff-only origin main
```

If Git refuses the pull or reports conflicts, preserve your local work and resolve the branch state before continuing; do not force-reset your changes.

Choose **one** setup method below. Docker runs PHP and MariaDB for you; the local method requires those programs separately.

## Start with Docker

Install Node.js 22.12+ and Docker Desktop / Docker Compose v2. Start Docker, then open a terminal in this project folder:

```sh
npm run setup
docker compose up --build
```

Open **http://localhost:5173** after the frontend reports that Vite is ready. The first launch downloads dependencies and imports `database_export/sip_rate.sql` automatically. PHP runs in its own container and MariaDB in another. Only the frontend port is exposed to your computer.

`npm run setup` creates an ignored `.env` with new random database passwords. It preserves an existing `.env`. Keep it private and keep the database password unchanged when reusing an existing database volume.

Stop with Ctrl+C, then `docker compose down`. The database remains in a named volume. Do **not** add `--volumes` unless you intend to erase all registered accounts, favourites and reviews. The SQL seed is imported only when the database volume is empty.

Docker configuration is included but was not executed in the authoring environment, which had no Docker engine. The latest A3 API run used a direct PHP 8.4.27/MariaDB 11.8.6 runtime. Earlier A2 results are recorded separately in [VERIFICATION.md](docs/VERIFICATION.md).

## Start with local PHP and MariaDB

Requirements: Node.js 22.12+, PHP 8.3+ with `pdo_mysql` and `mbstring`, and MariaDB 10.11. PHP sessions must have a writable save directory. No Composer packages are required by this API.

```sh
npm ci
npm run setup
```

Edit `.env` to match your MariaDB connection. The `DB_ROOT_PASSWORD` variable is used only by Docker; it does not change the password of an existing local database server.

Create an empty database and a development user using a database administrator account. Replace the password below with your chosen `DB_PASSWORD` from `.env`:

```sql
CREATE DATABASE sip_rate CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'sip_rate'@'127.0.0.1' IDENTIFIED BY 'YOUR_DB_PASSWORD';
GRANT ALL PRIVILEGES ON sip_rate.* TO 'sip_rate'@'127.0.0.1';
USE sip_rate;
SOURCE /absolute/path/to/project/database_export/sip_rate.sql;
```

Use the actual absolute SQL file path, with forward slashes. You may instead import that file into the empty `sip_rate` database using a database GUI. Import the combined file **once**; do not also import `schema.sql` and `seed.sql`.

```sh
npm run dev:all
```

This starts PHP at `127.0.0.1:8080` and Vite at `localhost:5173`. Open the Vite address. If your PHP executable is not on PATH, set `PHP_BIN` in your local `.env` to its executable path. PHP errors are logged in the terminal.

`npm run dev` starts only React/Vite. Use it when PHP is already running separately. `API_TARGET` can point Vite at another PHP server. The frontend always uses relative `/api` requests, so no separate browser API URL or permissive CORS policy is needed.

## VS Code Dev Container / Codespaces

The included dev container uses the same Compose services and opens `/workspace`. Select `fix/discover-suburb-loading` when creating a Codespace, or switch to it in an existing checkout. After creation, run `npm run dev` in its terminal and open forwarded port 5173. PHP and MariaDB are started by Compose. Node must be available to the host initialization command that creates `.env`; Codespaces supplies Node. This path is provided but has not been tested in this QA run.

## Build and test

```sh
npm run build
npm run lint
```

The build writes `dist/`. That is the frontend build output; it still requires the PHP API and MariaDB. GitHub Pages alone cannot run PHP or MariaDB. Do not upload a folder containing `.env` as a static site.

For integration checks against a **disposable development database containing the clean eight-café seed**, start the full application and run:

```sh
python scripts/test-api.py
```

Python 3 is required; no pip packages are used. The default endpoint is `http://127.0.0.1:8080/api`. For Docker, use the frontend's API proxy. In PowerShell:

```powershell
$env:API_BASE = "http://localhost:5173/api"
python scripts/test-api.py
```

Or in Bash:

```sh
API_BASE=http://localhost:5173/api python3 scripts/test-api.py
```

The script creates two unique test accounts and removes its own reviews/favourites; the accounts remain. It expects the supplied seed, including an initially unreviewed café. Do not run it against a production database or a shared database containing team acceptance data.

## How teammates should test

Open [the live A3 website](https://sipratemingshen26.alwaysdata.net/) in a browser. Each teammate should create a separate disposable account and use a unique test password. Local setup is only needed to change code or run development tests.

1. Record the branch/commit, URL, date, browser and device.
2. Browse, search and filter cafés; open a detail page and refresh it.
3. Register a disposable account, log out and log in again.
4. Save a café, refresh and log out/in to check persistence; then remove it.
5. Create a review with three ratings, edit it and delete it; check the displayed text and averages.
6. Change the display name, email and password. Check invalid inputs and confirm that updated credentials work while the old ones do not.
7. Check a second account, another browser session and a narrow/mobile layout using the full checklist.
8. Report issues with the page, reproduction steps, expected/actual results and a screenshot. Do not include passwords or private database credentials.

Use [TEAM-TESTING.md](docs/TEAM-TESTING.md) to record actual outcomes. A blank result is pending, not a pass.

## Deploy or update the A3 branch

The initial Alwaysdata deployment is complete. To deploy another instance or update it, build from `fix/discover-suburb-loading` and record the deployed commit. Deployment does not require merging first. A PHP-hosting deployment follows these steps:

1. Obtain hosting with PHP 8.3+, `pdo_mysql`, `mbstring`, Apache rewrite support, MariaDB and HTTPS.
2. Prepare the package from the A3 checkout:

   ```sh
   npm ci
   npm run build:hosting
   ```

3. For a new installation only, create an empty database and import the packaged `hosting/sip_rate.sql` once. Preserve the live database during updates; do not reimport the seed over team accounts or reviews.
4. Upload the contents of `hosting/public_html/` as the web root. Place `hosting/backend/` outside that public directory, as its sibling.
5. Copy `hosting/.env.example` to a private `.env` beside `backend/`, enter the host's database settings and use `SECURE_COOKIES=1` for HTTPS. Keep credentials, SQL and source archives outside the public web root.
6. Enable HTTPS, check `/api/health`, and verify direct navigation/refresh of `/account` and `/cafes/1`.
7. Share the actual HTTPS URL with teammates and run acceptance checks before recording deployment as complete.

Build on a development computer, not on the 256 MB free host. The packaging script rebuilds `hosting/`; keep host credentials outside that generated directory and preserve/recreate the existing `hosting/.env -> ../.env` link after uploading. Update files without deleting the live `.env` or database. Full requirements and troubleshooting are in [DEPLOYMENT.md](docs/DEPLOYMENT.md). Production Docker needs an existing server and HTTPS reverse proxy and has not been deployed.

## Team branch and merge workflow

For additional work after acceptance, create a separate feature branch from the latest `main`:

```sh
git fetch origin
git switch main
git pull --ff-only origin main
git switch -c feature/your-change
```

Commit and push your work, then open a pull request targeting `main`. Explain what changed and how it was checked, and agree on a reviewer/merger within the team. The accepted A3 deployment branch was merged through PR #2. Later changes to `main` do not automatically update the live website; deployment remains a separate operation.

## Export the database

The included `database_export/sip_rate.sql` contains the full schema and clean demonstration content. To export your own Docker database after adding data, use a Bash-compatible terminal from the project root:

```sh
sh scripts/export-db.sh
```

This creates `database_export/sip_rate-current.sql`. Inspect your export before including it in a public repository: live user emails and password hashes are sensitive. The supplied clean export contains only inactive fictional demonstration accounts.

## Project structure

| Path                    | Purpose                                                                |
| ----------------------- | ---------------------------------------------------------------------- |
| `src/views/`            | Discovery, details, authentication, account, favourites, review editor |
| `src/components/`       | Shared navigation, cards, status messages and footer                   |
| `src/lib/`              | Typed API client, request state and authentication context             |
| `src/styles.css`        | Figma colours, typography, layout and responsive rules                 |
| `backend/api.php`       | HTTP routes, input validation and ownership checks                     |
| `backend/bootstrap.php` | Environment, PDO, sessions and shared query helpers                    |
| `public/`               | Original coffee photos, exported icons and Apache API entry point      |
| `database_export/`      | Schema, seed and combined SQL export                                   |
| `compose.yaml`          | React, PHP and MariaDB development services                            |
| `Dockerfile` / `compose.production.yaml` | Prepared production container configuration                  |
| `scripts/package-hosting.mjs` | Creates the PHP-hosting package from an explicit file allowlist          |
| `scripts/test-api.py` | Real HTTP API integration checks                                          |
| `docs/`                 | Architecture, demo, submission and verification notes                  |

## Public GitHub repository

The project is published at https://github.com/mingshenyap666-hub/sip-and-rate-a2.
It is a public fork of the lecturer starter and includes the original commit history.
Use this project URL in the assessment report.

Use the branch-specific commands in **Get the correct version** above for the latest A3 work.

The repository excludes local passwords, installed dependencies and disposable test accounts. The clean SQL export is included in `database_export/sip_rate.sql`. Keep each group member's changes in Git so actual contributions remain traceable.

## Before submission

Use this checklist when preparing the actual submission:

1. Keep the hosted HTTPS site available through marking and record the exact accepted Git commit in the report.
2. Use the accepted `main` source. Team completion was confirmed by Ming Shen and PR #2 was merged on 29 November; check any later changes separately.
3. Prepare the **full source ZIP**, clean SQL and README. Include source, configuration and assets, not only `dist/` or `hosting/`. Exclude `.env`, installed dependencies and disposable QA files.
4. Complete the required **450–550-word English PDF report** with team names/IDs, actual contributions, the website URL and the public GitHub repository link.
5. Prepare the live demonstration and each member's explanation of the code. Confirm the final deadline and submission instructions in the assessment brief and Canvas.

Follow [TEAM-TESTING.md](docs/TEAM-TESTING.md) and [DEPLOYMENT.md](docs/DEPLOYMENT.md). The older `docs/DEMO-AND-SUBMISSION.md` records the A2 walkthrough. See [ARCHITECTURE.md](docs/ARCHITECTURE.md) for attribution and scope. Email verification, forgotten-password email recovery, café administration, payments and food ordering are not implemented; authenticated email/password changes are implemented.

The implementation and documentation were prepared with AI assistance. Each member should review and understand the code they present and follow the course's disclosure requirements. This README records project progress; it does not mean the assessment has been submitted.

Starter: https://github.com/johannesmx/AW-project-26T3

Design: https://www.figma.com/design/1NODjdh6W3yms4VBdvi6fP?node-id=14-64
