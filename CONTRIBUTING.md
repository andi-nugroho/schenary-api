# Contributing to Schenary

Thank you for your interest in contributing to Schenary! Please take a moment to review these guidelines and our [Code of Conduct](./CODE_OF_CONDUCT.md) before opening an issue or pull request.

> **Security issues:** Never report vulnerabilities in a public issue. Follow [SECURITY.md](./SECURITY.md) instead.

## Getting Started

### Prerequisites

- **Rust** (`1.100+`, edition `2024`) and Cargo
- **Node.js** and **npm** (for `web/`)
- **`ffmpeg`** on `PATH` (for voice note audio tests and local API runs)
- A **Supabase** / PostgreSQL database for integration tests marked `#[ignore]`
- *(Optional)* **Tauri CLI v2** (`@tauri-apps/cli@2`) when working on `desktop/`

### Local Setup

```bash
git clone https://github.com/andi-nugroho/schenary-api.git
cd schenary-api

cp api/.env.example api/.env
cp web/.env.example web/.env.local
cd web && npm install && cd ..
```

Apply migrations `0001_init.sql` through `0004_active_hours_and_start_dates.sql` from `supabase/migrations/` to your development database. Never commit `.env` or `.env.local` files or real credentials.

## Pull Request Workflow

1. **Fork or branch** from `main` using a descriptive branch name (e.g., `feat/weekly-summary`, `fix/overnight-active-hours`, `docs/readme-update`).
2. **Keep changes focused:** One logical improvement or bug fix per pull request makes review faster and safer.
3. **Run all relevant checks** before pushing (see [Verification Checklist](#verification-checklist)).
4. **Update documentation** when changing endpoints, environment variables, migrations, or UI behavior.
5. **Open a pull request** summarizing what changed, why, and how it was tested.

## Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:` — new feature
- `fix:` — bug fix
- `docs:` — documentation changes
- `refactor:` — code restructuring without behavior change
- `test:` — adding or updating tests
- `chore:` — maintenance, dependencies, or tooling

Example: `fix: prevent overdue badge before end-of-day deadline`

## Architecture & Coding Conventions

Please respect the repository's design boundaries when making changes:

### Backend (`api/`)

- **Keep `domain/` pure:** Modules under `api/src/domain/` must never access the database, filesystem, or network. Always pass the current timestamp as a parameter.
- **Filter every query by `user_id`:** Backend connections bypass Supabase RLS, so every SQLx query in `api/src/db/` must explicitly scope by `user_id`.
- **Route protection:** Every HTTP route registered in `routes::router` must remain behind the `require_owner` middleware.
- **Transactional planning:** Start task, schedule, routine, and settings mutations with `services::plan::begin` and finish with `services::plan::commit` (never call `tx.commit()` directly) so the reminder queue stays consistent.
- **Upstream errors:** Return HTTP `503` instead of `502` or `504` for upstream AI or speech failures so Cloudflare does not replace JSON error responses.
- **UTC storage, local display:** Store timestamps in UTC and resolve owner local time via `AppState::now` (`domain/time.rs`). Do not hardcode `Asia/Jakarta` or `+07:00` outside `DEFAULT_ZONE`.
- **AI boundaries:** DeepSeek only parses text into structured JSON (`api/src/ai/contract.rs`). Human-facing replies are composed deterministically in `api/src/domain/reply.rs` and formatted for TTS in `api/src/domain/spoken.rs`.

### Database (`supabase/migrations/`)

- Always add a **new** numbered migration file for schema changes; never edit migrations that have already been applied.
- Enable Row Level Security and define the `owner_all` policy on every new user table.

### Frontend (`web/`) & Desktop (`desktop/`)

- **Data access:** Read data through `web/lib/resource.ts` and mutate through `web/lib/data.ts` so all mounted views refresh consistently.
- **Auth bundle size:** Only dynamically import `@supabase/auth-js` inside `web/lib/auth.ts`.
- **Shared UI:** Use `web/components/composer.tsx` for task input, `web/components/task-form.tsx` for editing tasks, `web/lib/turns.ts` for conversation state, and `web/components/logo.tsx` for logos.
- **Design rules:** Use custom block-based SVG icons in `web/components/icons.tsx` (no icon libraries or emojis). Reserve green for primary actions, active states, and completion; pair warnings with an icon; keep touch targets at least 44px.
- **Island parity:** Keep `web/lib/desktop.ts` window shapes aligned with `Shape` in `desktop/src/main.rs`. Any new Tauri IPC command must also be registered in `desktop/build.rs` and the `open_island` capability.

## Verification Checklist

Run the checks matching the directories you modified:

```bash
# Backend (api/)
cd api
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
cargo test -- --include-ignored   # requires DATABASE_URL; transactions roll back

# Web / PWA (web/)
cd web
npm run lint
npm run build

# Desktop (desktop/)
cd desktop
cargo check
```

## Reporting Bugs & Suggesting Features

When opening an issue:

- Clearly describe the expected vs. actual behavior (or the problem your feature solves).
- Include which surface is affected (`api`, `web`, `desktop`, or `supabase`).
- Note your OS, browser, or runtime version when relevant.
- Never paste secrets, tokens, or personal database URLs into issues or logs.

## License

By contributing to Schenary, you agree that your contributions will be licensed under the [MIT License](./LICENSE).
