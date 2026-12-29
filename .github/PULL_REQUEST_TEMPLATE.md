## Summary

Describe what changed and why. Link any related issue (`Closes #...`).

## Affected Surface

- [ ] `api/` (Rust / Axum)
- [ ] `web/` (Next.js / PWA)
- [ ] `desktop/` (Tauri v2 Island)
- [ ] `supabase/migrations/` (Database schema / RLS)
- [ ] `docker-compose.yml` / deployment config
- [ ] Documentation (`README.md`, `docs/`, etc.)

## Type of Change

- [ ] Bug fix (`fix`)
- [ ] New feature (`feat`)
- [ ] Refactor (`refactor`)
- [ ] Documentation (`docs`)
- [ ] Maintenance / tooling (`chore`)

## Architecture & Safety Checklist

- [ ] No secrets, API keys, tokens, or `.env` files are included in this PR.
- [ ] Any new SQLx query filters explicitly by `user_id` (`api/src/db/`).
- [ ] Any new HTTP route remains behind `require_owner` (`api/src/routes/mod.rs`).
- [ ] Task, routine, schedule, and settings mutations use `services::plan::begin` and `services::plan::commit` (not `tx.commit()`).
- [ ] Upstream AI/speech failures return HTTP `503` (not `502` or `504`).
- [ ] `api/src/domain/` remains free of database, filesystem, and network calls.
- [ ] Timestamps are stored in UTC and displayed using local timezone helpers (`AppState::now` / `web/lib/time.ts`).
- [ ] Schema changes use a new numbered file in `supabase/migrations/` with RLS enabled (existing migrations untouched).
- [ ] Desktop island shape changes stay aligned between `web/lib/desktop.ts` and `desktop/src/main.rs` (new commands registered in `desktop/build.rs`).

## Verification

Check the commands you ran locally:

- [ ] `cd api && cargo fmt --check && cargo clippy --all-targets -- -D warnings`
- [ ] `cd api && cargo test`
- [ ] `cd api && cargo test -- --include-ignored` (if database logic changed)
- [ ] `cd web && npm run lint && npm run build`
- [ ] `cd desktop && cargo check`
- [ ] Not applicable (docs-only change)

## Screenshots / Notes

Optional screenshots, curl output, or migration notes for reviewers.
