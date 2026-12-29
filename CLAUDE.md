# Schenary

Single-user personal assistant for tasks and schedules. Sources of truth: `docs/PRD.md`, `docs/DESIGN.md`, `docs/MIGRASI-DATABASE.md`. Status: `PROGRESS.md`.

## Commands

| Purpose | Folder | Command |
|---|---|---|
| Run API (`127.0.0.1:8080`) | `api` | `cargo run` |
| Run web (`localhost:3000`) | `web` | `npm run dev` |
| Format and lint API | `api` | `cargo fmt --check` and `cargo clippy --all-targets -- -D warnings` |
| API tests without database | `api` | `cargo test` |
| API tests with database | `api` | `cargo test -- --include-ignored` |
| Run desktop island (web and API must be running) | `desktop` | `cargo run` |
| Build Windows installer | `desktop` | `npx @tauri-apps/cli@2 build`, with `SCHENARY_WEB_URL` set |
| Lint and build web | `web` | `npm run lint` and `npm run build` |

Database tests run against the real `DATABASE_URL` inside transactions that are always rolled back. DeepSeek and Azure tests always use mock servers.

## Project rules

- Complete one PRD Section 9 stage at a time, then stop and report.
- No comments in code, including SQL.
- Secrets live only in `api/.env`, filled in by the owner. Never print or log them.
- Every query must filter by `user_id`, because the backend connection bypasses RLS.
- Every route in `routes::router` goes through `require_owner`.
- The AI only parses text into JSON (`api/src/ai/contract.rs`). Task numbers in the prompt are list positions, mapped to UUIDs by the backend.
- Reply sentences are constructed in `api/src/domain/reply.rs`, not by the AI. The tone is casual, and `domain/spoken.rs` converts times and months into spoken wording before sending to Azure.
- Never respond with HTTP `502` or `504`, because Cloudflare replaces them with its own error page. Use `503`.
- If an AI response is rejected while a clarification is pending, `services::messages::handle` closes that clarification and re-parses the message.
- `domain/` must not touch the database or network. The current time is always passed in as a parameter.
- Store UTC, display local time. The owner's timezone lives in `settings.timezone`, read via `AppState::now` and passed as `Local` (`domain/time.rs`). Do not write `Asia/Jakarta` or `+07:00` in code outside `DEFAULT_ZONE`.
- Web and island use the device timezone (`web/lib/time.ts`). `web/lib/zone.ts` reports to `PUT /v1/timezone` only when the device timezone changes, so the last device to move wins.
- Every mutation to tasks, schedules, or settings starts with `services::plan::begin`, which acquires the per-owner queue lock.
- That transaction closes with `services::plan::commit`, which rebuilds the reminder queue. Never call `tx.commit()` directly.
- `api/src/worker.rs` runs every 15 seconds: dispatches reminders and moves missed blocks.
- `/v1/events` emits `changed` (data changed) and `notice` (reminder for the island).
- VN: `api/src/audio.rs` converts recordings with `ffmpeg`, `api/src/speech.rs` calls Azure. Tests use a mock server via `AZURE_SPEECH_BASE_URL`.
- All task input fields use `web/components/composer.tsx`, and conversations use `web/lib/turns.ts`.
- Island shapes in `web/lib/desktop.ts` must match `Shape` in `desktop/src/main.rs`.
- The island may only invoke the `shape` and `remind` commands in `desktop/src/main.rs`. New commands must also be registered in `desktop/build.rs` and in the `open_island` permission.
- On the web, data is read via `lib/resource.ts` and mutated via `lib/data.ts`, so all screens stay in sync.
- Auth sessions are read via `web/lib/auth.ts`. `@supabase/auth-js` may only be imported dynamically there, to keep initial JS small.
- Logos use `web/components/logo.tsx`, not `next/image`.
- Schema changes go through new files in `supabase/migrations/`; never edit migrations that have already been applied.
- Do not access or deploy to the friend's server.

## UI guidelines

- Icons are custom-drawn in `web/components/icons.tsx` from blocks, echoing schedule blocks. Do not use icon libraries or emojis.
- Green is only for primary actions, active state, and completed state. Warnings must always include an icon.
- Minimum touch target size is 44px. Navigation only displays pages that already exist.

## Approved deviations from the docs

- `settings.reply_mode` and `tasks.fixed_start` were added.
- Custom icons replace Lucide.
- No Docker for local development.
- The island is larger than in `DESIGN.md` Section 10 and includes a tucked shape. Sizes live in `Shape::size` in `desktop/src/main.rs`.
- The island has a per-day schedule list that can navigate to any date (`web/components/agenda.tsx`), not in the PRD. The selected row appears at the top with its actions.
- Routines (`routines`) generate ordinary tasks for 7 days with `routine_id`. New days are populated by `services::routines::extend`, called by `plan::keep_up` from the worker. Deleting a single day cancels it so it is not recreated.
- Active hours (`work_hours`) may cross midnight and belong to the day they start on. No blocks are allowed outside active hours, including user-specified fixed times. Replaces PRD F6.6.
- `tasks.starts_on` is the earliest day a task may be worked on. If set without a deadline, the task is placed on that date and the H-3 rule is skipped. `due_at` is strictly for deadlines.
- Changing timezone shifts routines to the new local time. Fixed-time appointments do not shift.
- The **Routines** and **Settings** panels in the island reuse the web components (`routine-list.tsx`, `settings-sections.tsx`) with the `login` shape. `Sheet` fills the island window via `.island .sheet`.
- Monthly routines use `routines.month_day` with empty `weekdays`, generating tasks up to 31 days ahead. If a date does not exist in a given month, it falls on that month's last day. Yearly routines are not implemented yet.
- Reply voice uses `id-ID-Gadis:DragonHDLatestNeural` instead of `id-ID-GadisNeural`. The HD voice ignores pitch, so the Pitch setting is hidden.
- Tasks are placed from tomorrow until H-3 before the deadline (`Planner::preferred`). If they do not fit, today through the deadline is searched, and other flexible tasks are shifted without asking. Fixed-time tasks are never shifted, and the daily limit still applies. Replaces PRD F6.3 and F6.5.
- Missed blocks are moved immediately without a 15-minute grace period (PRD F7), and `missed` blocks are not sent to the UI.
- Yellow appears only after the deadline has actually passed (`planner::is_overdue`).
- The task edit form (`web/components/task-form.tsx`) is shared between the web app and the island.
- Web Push is hand-implemented in `api/src/push.rs` instead of the `web-push` crate.
