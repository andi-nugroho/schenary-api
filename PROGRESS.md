# Progress

| Stage | Scope | Status |
|---|---|---|
| 1 | Database, login, task CRUD, text to AI to tasks | Code complete, pending testing with real login and DeepSeek |
| 2 | Scheduler, Today, Schedule, Settings screens, and onboarding | Code and automated tests complete, pending testing with real login and DeepSeek |
| 3 | Voice notes (VN) and spoken replies | Code and automated tests complete, pending testing with real voice and Azure |
| 4 | PWA, push, rescheduling, escalating notifications, SSE, Docker, deploy guide | Code and automated tests complete, pending deployment and phone testing |
| 5 | Speed and cost | Code and automated tests complete, real cost awaiting DeepSeek usage |
| 6 | Tauri desktop island | Code and automated tests complete, pending live web URL and daily testing |

All stages are written. Next: daily testing with a real account, voice, and phone, then deploy.

## Stage 1 notes

- Migration `0001_init.sql` was applied to the Singapore Supabase project (`ap-southeast-1`) on December 23, 2026. The old project in `eu-west-1` is no longer used.

## Stage 2 notes

- Tests: 53 unit tests, 19 integration tests (local Postgres and live Supabase), 27 steps in Edge with mocked login and AI at widths 320, 380, 768, and 1366 px.
- Additional endpoint outside the PRD table: `POST /v1/tasks/{id}/schedule`, to execute the option from F6.5.
- `PATCH /v1/tasks/{id}` now returns an answer containing the reply text and schedule, not just the task.

## Stage 3 notes

- Tests: 63 unit tests, 32 integration tests, 12 browser steps with mocked microphone and Azure. The real Azure key and region were checked via the voice list endpoint without consuming quota.
- Local integration tests occasionally fail on the first run (mock server does not respond; timeout is 20 seconds instead of 10), then pass on the next run. Suspected cause: antivirus scanner. Not yet confirmed.
- The API requires `ffmpeg` on the machine running it. The Docker image already installs it.
- `POST /v1/messages/voice` returns `heard` (the recognized text) alongside the answer. If the AI call fails, `heard` is still returned so there is no need to re-record.
- The **Fix** (*Perbaiki*) button deletes new tasks created from that VN, then sends the corrected text.
- The voice cache lives in API memory for the last 64 sentences and is cleared when the API restarts.

## Stage 4 notes

- Tests: 61 unit tests, 25 integration tests, 27 Stage 2 browser steps, and 9 Stage 4 browser steps. Tests requiring a database also passed on live Supabase.
- Real push delivery was verified in Edge via Microsoft's push service using test keys. Android and iPhone have not been tested yet.
- Push encryption is hand-written in `api/src/push.rs` because the `web-push` crate mentioned in the PRD requires OpenSSL. Output was verified against the official RFC 8291 test vectors.
- Reminders falling inside quiet hours are shifted to the end of quiet hours, or skipped if the scheduled block has already passed.
- The API is deployed via Coolify using the image built by GitHub Actions (`.github/workflows/api.yml`). `docker-compose.yml` remains available for running without Coolify.
- Deployment steps are in `docs/PANDUAN-DEPLOY.md`.

## Stage 5 notes

- Initial JS (scripts in HTML, gzipped) dropped from 180 KB to 150 KB. The auth library is loaded only when logging in or when the session needs refreshing.
- Measured in Edge under slow 4G and 4x CPU throttling with the server on a laptop: repeat visits ~0.5 s (target 1.5 s), first visit ~2.2 s.
- One AI-routed message runs ~14 queries. From the laptop to Singapore Supabase, one query takes ~27 ms, so the database portion is ~0.4 s. Real DeepSeek and Azure latencies have not been measured yet.
- `GET /v1/usage` reads `ai_usage` and the remaining DeepSeek balance (`/user/balance`, cached for 10 minutes). Only the USD balance is read.
- A warning appears when recorded cost reaches 75% of recorded cost plus remaining balance. Usage of the DeepSeek key outside Schenary is not tracked.
- DeepSeek pricing in `api/src/ai/cost.rs` was verified against official documentation on December 24, 2026. Chinese public holidays are still counted as peak hours.

## Stage 6 notes

- The app lives in `desktop/`, and its page is `/island` in the web app.
- Tests: 11 steps in the running Windows app (size, position, login, buttons, notifications, permissions, single instance), plus real mouse clicks for opening, clicking outside, and pressing Esc.
- December 23, 2026 overhaul: text and VN input, icon buttons, can tuck to the top edge. The web page passed 15 browser steps, but the Windows app with the new sizes and microphone permissions has not been built or tested yet.
- Version 0.1.1 (December 24, 2026): the **View schedule** (*Lihat jadwal*) button opens the **Today** and **Tomorrow** list. Passed 23 browser steps with mock data. Installed on the laptop, but not yet tested with a real account.
- Schedule rows in the island can be selected, then started, completed, or snoozed without closing the list. Old missed blocks are no longer shown. Passed 11 browser steps with mock data.
- When text wraps to more than one line, the island switches to a taller shape. The input shows up to 3 lines, and the rest scrolls. Passed 8 browser steps.
- The web URL is baked in at build time via `SCHENARY_WEB_URL`, so the installer must be rebuilt once the web app has a permanent URL.
- The island launches automatically with Windows. The entry is written by the installer via `desktop/installer.nsh` and removed by Tauri's built-in uninstaller.
- The installer is served by the web app from `web/public/unduh/Schenary.exe`, with a download button in **Settings** that is shown only on Windows.

## Routines (December 24, 2026)

- Recurring daily tasks managed under **Tasks** → **Routines**, or via text and VN. Not in the original PRD.
- Each routine creates ordinary tasks from today through 6 days ahead. The worker adds new days and cleans up past ones.
- The AI now receives each task's scheduled time so requests like "undur sejam" ("push back an hour") can be calculated.
- Migration `0002_routines.sql` was applied to live Supabase on December 24, 2026.
- Tests: 69 unit tests, 40 integration tests, 11 routine browser steps, and 23 island browser steps. All run against local Postgres with mocked AI and speech.

## New placement rules (December 24, 2026)

- New tasks are placed starting tomorrow up to H-3 (3 days) before the deadline. If they do not fit, today is used and other flexible blocks are shifted. The reply mentions what was shifted.
- Missed blocks are rescheduled on the next worker tick (at most ~15 seconds) and no longer appear at their old time. Yellow only appears on the deadline day.
- The schedule list in the island can navigate to any date with arrows. Clicking the day name jumps back to today. Clicking an already-selected row opens the edit form.
- Scheduled blocks can be edited from the island via **Edit** (*Ubah*), using the same form as the web app.
- Date and time fields are constrained to the screen width. Passed in Edge at widths from 320 to 1280 px. Safari on iPhone has not been tested yet.
- Tests: 74 unit tests, 41 integration tests, and 14 new browser steps. Existing browser tests for tasks, schedule, voice, reminders, routines, and the island also passed.
- Not yet tested: the island app on Windows with the new form, and live DeepSeek with the "kerjakan hari ini" ("do it today") instruction.

## Notes

- One database round-trip from Indonesia takes around 40 ms.

## Fix for permanently failing messages (December 25, 2026)

- A monthly routine request created an invalid pending clarification, causing all subsequent messages to be rejected too. Invalid pending clarifications are now closed and the message is re-parsed.
- AI and speech failures return status code `503` so Cloudflare does not replace the original error message.

## Monthly routines and new voice (December 25, 2026)

- Routines can now be monthly, via message, VN, and form. Without a specified time, they start at 09:00.
- Reply voice uses Gadis HD at `-10%` speed. Replies are phrased casually and times are formatted for spoken reading.
- Schema: `supabase/migrations/0003_monthly_routines_and_voice.sql`.
- Not yet tested: live DeepSeek for monthly routines, and whether the HD voice counts under Azure's free tier.

CI/CD: every push to `main` that modifies `api` deploys the API automatically via the `deploy` step in `.github/workflows/api.yml`. The Coolify token expires around December 25, 2027.

## Active hours, start dates, and timezone (December 29, 2026)

- Active hours can span midnight, for example 13:00 to 01:00. Any schedule outside them is rejected.
- Tasks have a start date (`starts_on`) separate from the deadline, configurable via message, VN, and form.
- Routines support Daily, Weekly, and Monthly options.
- The island now includes Routines and Settings panels, and its task form includes the start date.
- Tasks with a 23:59 deadline are no longer marked overdue starting at 00:00 on that day.
- Timezone follows the device, e.g., WIB to WITA.
- Schema: `supabase/migrations/0004_active_hours_and_start_dates.sql`, applied to live Supabase on December 29, 2026.
- Tests: 92 unit tests, 48 integration tests, and 16 new browser steps.
- Not yet tested: live DeepSeek with the new instructions, the island on Windows, and timezone switching on a real phone.
