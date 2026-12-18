# Android Local APK Port Plan

## Fixed delivery target

Deliver an installable Android APK that runs the application on the user's Android phone only. The phone hosts the UI, application API, task engine, scheduler, SQLite database, account state, downloaded images, logs, and results. No user-owned server, rented server, Docker host, or continuously running cloud runtime is part of the product.

GitHub Actions is a build-and-test environment only. It must never host the monitoring workload or hold user cookies, account state, AI keys, or runtime data.

## Repository baseline

- Repository: `kuaile684-sys/ai-goofish-monitor`
- Baseline branch: `master`
- Baseline commit: `77f8d75869acd65f9dba72731b95c7c49ea67bdf`
- Port branch: `android/local-apk-port`
- Existing application: Python 3 / FastAPI backend, Vue 3 + Vite frontend, SQLite persistence, APScheduler, Playwright scraper, and a subprocess-based task runner.
- Existing source layout and tests are retained; Android support is added as a separate runtime target.

## Preserve versus adapt

### Preserve

- Domain models, task rules, keyword filtering, AI prompt generation and response parsing.
- Result normalization, result history, price history, blacklist, account strategy, notification providers, and existing API contracts wherever possible.
- Vue 3 views, components, translations, and existing API client behavior wherever possible.
- SQLite schema and legacy data import behavior, with Android-private storage paths.
- Existing unit and integration tests as regression coverage.

### Android-specific adaptation required

1. **Application lifecycle and background execution**
   - Add an Android native foreground service as the owner of the local application runtime.
   - Add persistent notification, explicit start/stop controls, boot-recovery policy where Android permits it, and task-state reconciliation after process recreation.
   - Do not promise uninterrupted work after force-stop, vendor battery-killer termination, or user revocation of background permissions.

2. **Python runtime and local API**
   - Package the supported Python runtime and backend dependencies into the APK.
   - Bind the local API only to loopback; never expose the service on the LAN by default.
   - Keep the existing API routes and Vue UI contract stable.
   - Store database, prompts, account state, images, logs, and result files in Android app-private storage; never use repository-relative writable paths at runtime.

3. **Browser automation**
   - Playwright's bundled desktop Chromium is not an Android runtime and must not be shipped as-is.
   - Replace only the browser-control adapter with an Android-compatible WebView/browser bridge. The existing scraper's parsing, filtering, task, AI, and persistence logic remains reusable.
   - Support interactive login in an Android WebView, secure extraction/persistence of the resulting session state, page navigation, search/detail collection, and cancellation.
   - The adapter must expose a narrow interface and have deterministic mocked tests before live-device validation.

4. **Task execution**
   - Replace `asyncio.create_subprocess_exec` task spawning with in-process task execution managed by the foreground service.
   - Preserve task IDs, lifecycle hooks, logs, failure guard behavior, stop semantics, and duplicate-run prevention.
   - Scheduler callbacks must dispatch through the same in-process task manager.

5. **Frontend and Android shell**
   - Build the existing Vue application and package its static assets inside the APK.
   - Host the UI in an Android WebView against the loopback API.
   - Configure WebView history routing, WebSocket support, file/image access only where required, and safe navigation boundaries.

6. **Secrets and privacy**
   - Keep AI keys and account session data on-device using Android-private storage; use Android Keystore-backed encryption for sensitive values.
   - Never commit real credentials, cookies, session JSON, or user monitoring data.
   - GitHub Actions must use only build inputs and public dependency sources; APK artifacts must not contain test credentials.

## Implementation sequence and acceptance gates

### A0 — Port branch and baseline (this change)

- Create an isolated branch from the recorded baseline commit.
- Record architecture constraints and acceptance gates.
- Do not modify the existing production/default branch.

### A1 — Android build skeleton

- Add Gradle wrapper, Android application module, manifest, launcher activity, WebView shell, and foreground-service declaration.
- Add a GitHub Actions workflow that builds a debug APK on pull request and manual dispatch.
- Acceptance: clean GitHub-hosted build produces an APK artifact; app installs and opens a local placeholder screen on an Android emulator.

### A2 — Embedded backend and storage

- Integrate the supported embedded Python runtime.
- Add Android path-provider/configuration injection and loopback API lifecycle.
- Acceptance: packaged app starts the backend, `/health` responds locally, SQLite initializes in app-private storage, and process restart does not lose tasks/results.

### A3 — In-process task runner and scheduler

- Introduce a task-runner interface; retain the desktop subprocess implementation and add the Android in-process implementation.
- Move scheduler dispatch behind that interface.
- Acceptance: existing task lifecycle, failure guard, start/stop, logs, and scheduler tests pass; Android smoke test runs a mocked task without spawning a child process.

### A4 — Android browser adapter

- Add WebView-backed browser automation behind a scraper adapter.
- Preserve parsing and business decisions; do not fork scraper rules.
- Acceptance: Android login/session persistence, search-page extraction, detail-page extraction, pagination, timeout, cancellation, and failure recovery pass mocked tests and then device smoke tests.

### A5 — Full application integration

- Package Vue assets; verify all current views and API calls inside the APK.
- Verify accounts, task CRUD, scheduling, AI requests, notifications, result history, images, logs, and WebSocket updates.
- Acceptance: end-to-end Android smoke suite passes using a test account and test AI endpoint; no secrets are included in build artifacts.

### A6 — Release APK

- Add reproducible release build and signing configuration without storing signing secrets in the repository.
- Publish APK as a GitHub Actions artifact/release asset.
- Acceptance: install/upgrade/uninstall behavior, app-private data behavior, foreground notification, battery guidance, and recovery behavior are documented and verified on a physical Android device.

## Required regression and delivery evidence

Every implementation stage must report:
- Exact changed files and commit SHA.
- Build/test commands and actual pass/fail results.
- Android emulator/device and Android API level used, when applicable.
- Screenshots or logs for runtime acceptance gates.
- Known limitations and the next acceptance gate.

Do not mark an acceptance gate passed from source inspection alone. Do not claim a usable APK until it has been built, installed, launched, and exercised on Android.
