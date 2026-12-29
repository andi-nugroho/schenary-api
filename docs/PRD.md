# PRD — Schenary

Voice-first personal assistant for tasks and schedules. Built for a single user (the owner), not for sale.
Version 1.3, December 23, 2026.

## 1. Goal
Send a voice note (VN), and the schedule sorts itself out. If a task is missed, Schenary finds another time slot and escalates reminders.

Success metrics:
- Time from finishing a VN to text reply appearing: under 4 seconds (target).
- Home page loads in under 1.5 seconds on repeat visits (target).
- A $2 DeepSeek balance lasts for months.

## 2. Scope

| In v1 | Out of v1 |
|---|---|
| Voice notes (primary) and text | Photo/screenshot input |
| Task extraction, duplicate/update detection | Multi-user, sign-ups, billing |
| Automatic scheduling and rescheduling | Google Calendar (possible v2) |
| Voice or text replies | Native mobile app |
| PWA + escalating push notifications | Full offline mode |
| Phone and laptop sync | |
| Tauri desktop island on laptop (final stage) | |

## 3. Features

### F0. Onboarding (required on first sign-in)
You fill in:
1. **Working days** (e.g., Monday–Friday).
2. **Working hours** for each day; multiple ranges are allowed (e.g., 09:00–12:00 and 19:00–22:00).
3. **Daily task limit** (default 5 hours).
4. Recurring busy times (optional).

The scheduler does not schedule anything until onboarding is complete. Everything can be changed in Settings.

### F1. Voice note (primary)
- One large microphone button on the main screen. Tap to start, tap again to send. Maximum 60 seconds (limit of the speech-to-text API used); recording stops and sends automatically at 60 seconds.
- Flow: record (`MediaRecorder`) → backend (convert to WAV) → Azure speech-to-text → rules → (DeepSeek if needed) → scheduler → reply.
- The transcript is displayed and can be corrected.
- Audio is not stored after transcription.
- If speech is unreadable (empty transcript), Schenary asks you to repeat without calling the AI.

### F2. Text
Text input next to the microphone button. Same flow without speech-to-text.

### F3. Reply format
1. Explicit request wins: "jawab pakai suara" ("reply with voice") / "jawab pakai teks" ("reply with text").
2. Otherwise: voice notes get a spoken reply (text is still shown), text gets a text reply.

### F4. Task understanding
**Rules first, AI second.** The following commands are handled in code without DeepSeek, only when the entire sentence matches:

| Example | Action |
|---|---|
| "selesai", "udah beres" ("done") | Mark active block as done |
| "tunda", "nanti aja" ("snooze", "later") | Snooze 30 minutes |
| "hari ini ada apa", "besok ada apa" ("what's on today/tomorrow") | Show schedule |
| "jawab pakai suara/teks" (nothing else) | Change reply mode |

Everything else is sent to DeepSeek for **parsing only**. All execution is performed by the backend.

A single sentence can yield multiple tasks: title, deadline, estimated duration, priority.
Each task is classified as: `new`, `duplicate`, `update`, `subtask`, `done`, `cancel`.

### F5. Clarifying questions
- Asked only when missing information affects the schedule (e.g., no deadline or ambiguous "tomorrow").
- One question per turn, maximum two rounds. After that, make a reasonable assumption and state it.
- Unspecified duration is never asked about: default to 60 minutes.

### F6. Automatic scheduling (backend, no AI)
1. Load working days and hours, recurring busy times (classes, etc.), and existing blocks.
2. Sort tasks: earliest deadline first, then priority.
3. Place in the first free gap large enough, with a 10-minute buffer.
   - Only within working days and hours.
   - Daily task total must not exceed the daily limit. If full, move to the next working day.
4. Long tasks are split (minimum 30 minutes per block).
5. If a task does not fit before its deadline: notify the user and offer choices (add hours, exceed the daily limit once, or shift another task). Never silently violate limits.
6. Explicit times mentioned by the user (`fixed_start`) are still used even outside working hours, as long as they do not conflict.

### F7. Rescheduling
- When a block ends without being marked done (15-minute grace period): mark block `missed`, increment `miss_count`, and automatically find a new slot within working days, working hours, and daily limits.
- Confirmation is only asked if a deadline is at risk or another block must be shifted.

### F8. Escalating notifications

| Condition | Level | Default behavior |
|---|---|---|
| Never missed | 0 | 10 minutes before start |
| Missed once | 1 | 10 minutes before + at start |
| Missed twice | 2 | Before, at start, then every 15 minutes (max 4) |
| Missed 3+ times, or deadline < 24 hours | 3 | Every 5 minutes (max 10) until responded to |

- Opening a notification shows three actions: **Start** (*Kerjakan*), **Done** (*Selesai*), **Later** (*Nanti*).
- **Start** or **Done** stops the escalation sequence. **Later** snoozes for 30 minutes, up to 2 times per block.
- Quiet hours: 23:00–06:00 (configurable or can be disabled).

### F9. PWA
- Installable (manifest, icons, service worker).
- Web Push with VAPID keys.
- iPhone: requires iOS 16.4+ and the app must be added to the Home Screen first.

### F10. Reply voice (Gadis)
- Primary voice: Azure Speech `id-ID-GadisNeural`, generated on the backend so it sounds identical on phone and laptop.
- Initial settings: rate `+40%`, pitch `+50%`. This roughly matches the settings picked in Edge (1.4 and 2); tune by listening.
- Identical sentences are cached to avoid regenerating audio.
- Fallback if Azure fails or quota runs out: device `speechSynthesis`.
- Free F0 tier: 500,000 characters per month. Estimated usage: ±48,000 (20 replies × 80 chars × 30 days).

### F11. Multi-device
- Phone (PWA) and laptop share the same API, account, and database; CRUD works from both.
- Updates are pushed to open devices over Server-Sent Events (`/v1/events`), read via streaming `fetch` so the auth header can be attached.
- Pressing **Done** or **Start** on one device stops reminders on all devices.

### F12. Desktop island (Tauri, final stage)
- Small frameless, transparent, always-on-top window centered at the top edge of the screen. Target OS: Windows.
- Idle: title and time. Clicked: expands to show microphone, **Start**, and **Done**. Missed: yellow.
- Loads the `/island` page from Vercel; Tauri permissions apply only to that domain.
- Desktop notifications via the Tauri notification plugin, triggered by `/v1/events`. The app stays alive in the system tray.

## 4. Architecture

```
Phone (PWA) ────┐
                ├─HTTPS─> Cloudflare Tunnel ─> Rust API (friend's server) ─> Supabase
Laptop (Tauri) ─┘                               ├─ speech-to-text (Azure)
                                                ├─ DeepSeek (deepseek-flash)
                                                ├─ text-to-speech (Azure)
                                                ├─ scheduler
                                                └─ notification worker ─> Web Push / SSE
```

| Component | Choice |
|---|---|
| Frontend | Next.js (App Router), TypeScript, Tailwind, on Vercel |
| Backend | Rust: axum, tokio, sqlx, reqwest, web-push, jsonwebtoken, on friend's server (Debian, Docker) |
| Database & auth | Supabase (Postgres + Auth) |
| AI | DeepSeek API, model `deepseek-flash` |
| Speech-to-text | Azure Speech, `id-ID`, short-audio REST API (same resource as TTS) |
| Text-to-speech | Azure Speech, fallback `speechSynthesis` |
| Desktop | Tauri |

### Hosting on a friend's server (approved)
- Backend runs in Docker with `restart: unless-stopped`, listening only on `127.0.0.1`.
- External access goes through Cloudflare Tunnel without opening router ports. A fixed hostname (e.g., `api.schenary.com`) requires a domain registered on Cloudflare.
- CORS only allows your Vercel domain.
- The server admin can read `.env`: use API keys dedicated to Schenary that can be revoked easily.
- If the server, power, or internet there goes down, the app and notifications stop too.

Backend env vars: `DATABASE_URL`, `SUPABASE_URL`, `OWNER_USER_ID`, `DEEPSEEK_API_KEY`, `AZURE_SPEECH_KEY`, `AZURE_SPEECH_REGION`, `VAPID_PRIVATE_KEY`, `VAPID_PUBLIC_KEY`, `ALLOWED_ORIGIN`.

### Speech-to-text (Azure)
- One Speech resource (Free F0, region `eastasia`) for both VN-to-text and Gadis voice.
- Chrome and iPhone record in different formats (typically WebM and MP4), while this API only accepts WAV or OGG. The backend converts audio with `ffmpeg` (installed in the Docker image) into 16 kHz mono PCM WAV.
- Request: `POST https://{AZURE_SPEECH_REGION}.stt.speech.microsoft.com/speech/recognition/conversation/cognitiveservices/v1?language=id-ID`, headers `Ocp-Apim-Subscription-Key` and `Content-Type: audio/wav; codecs=audio/pcm; samplerate=16000`. This URL has not yet been tested against your resource.
- F0 tier: 5 hours of audio per month, 1 concurrent request (queued by the backend). Estimated usage: ±80 minutes per month.

## 5. API

| Method | Path | Function |
|---|---|---|
| POST | `/v1/messages/voice` | Send VN (multipart) |
| POST | `/v1/messages/text` | Send text |
| GET | `/v1/today` | Home screen data |
| GET | `/v1/schedule?from=&to=` | Schedule |
| GET/PATCH/DELETE | `/v1/tasks[/:id]` | Manage tasks |
| POST | `/v1/blocks/:id/{start,done,snooze}` | Actions on a block |
| POST/DELETE | `/v1/push/subscriptions` | Register devices |
| GET/PUT | `/v1/settings` | Settings and busy hours |
| POST | `/v1/tts` | Text → audio |
| GET | `/v1/events` | Cross-device updates (SSE) |

All endpoints verify the Supabase JWT (via JWKS) and accept only a single `OWNER_USER_ID`.

## 6. AI Contract

DeepSeek receives the text, current time (`Asia/Jakarta`), a compact list of active tasks, and any unanswered clarification. It responds with JSON:

```json
{
  "items": [
    {
      "action": "new",
      "task_id": null,
      "parent_id": null,
      "title": "Laporan Praktikum",
      "due_at": "2026-12-25T23:59:00+07:00",
      "duration_min": 120,
      "priority": 2,
      "fixed_start": null
    }
  ],
  "question": null,
  "reply_mode": null
}
```

The backend validates this JSON (`serde`). The AI only parses: it does not write to the database, pick time slots, or compose replies. All reply sentences are assembled by the backend from templates and scheduler results. `question` is populated only when required info is missing.

## 7. Token Savings

Rules:
1. **Disable thinking mode.** It is enabled by default and increases output tokens.
2. Use `deepseek-flash`, not `deepseek-v4-pro`, with JSON output.
3. Keep the system prompt fixed and place it first so it hits the prompt cache.
4. Send at most 20 active tasks and the last 4 messages, not the entire history.
5. `max_tokens` is `600`. Replies are not generated by the AI, so the output only needs JSON.
6. Done, Snooze, viewing the schedule, notifications, and rescheduling do not call the AI.
7. Log tokens for every call in the `ai_usage` table; warn at 75% balance spent.

`deepseek-flash` pricing per 1 million tokens (checked December 2026):

| | Off-peak | Peak |
|---|---|---|
| Input (cache hit) | $0.003 | $0.006 |
| Input (cache miss) | $0.15 | $0.30 |
| Output | $0.60 | $1.20 |

Peak hours: Monday–Friday 08:00–11:00 and 13:00–17:00 WIB (excluding Chinese public holidays).

Estimates for $2 at 20 AI requests per day, 10–20 words per request:

| Scenario per request | Cost | Total requests | Duration |
|---|---|---|---|
| Off-peak: 800 cache + 500 fresh + 150 output | ±$0.00017 | ±12,000 | ±20 months |
| Same, peak | ±$0.00033 | ±6,000 | ±10 months |
| Worst case: 1,300 uncached + 200 output, peak | ±$0.00063 | ±3,200 | ±5 months |

"Fresh" input contains your message (±20–40 tokens), current time, and the active task list. These numbers are based on assumed token counts, not measurements; reconcile against `ai_usage` after real use. Speech-to-text and reply audio (both Azure) do not consume DeepSeek balance.

## 8. Non-functional requirements
- **Fast:** show cached data first then refresh; show "processing" indicator immediately; initial JS under 150 KB gzip (target).
- **Secure:** API keys only on the backend; Supabase sign-ups disabled; RLS enabled.
- **Reliable:** if AI or speech-to-text fails, the text/recording stays on the device for retry.
- **Timezone:** store UTC, display WIB.

## 9. Stages
1. Database, login, task CRUD, text → AI → tasks.
2. Scheduler + Today and Schedule screens.
3. VN and reply voice (Gadis).
4. PWA, push, rescheduling, escalating notifications.
5. Polish and measure speed and cost.
6. Tauri desktop island for laptop.

## 10. Acceptance criteria
- Before onboarding is finished, no tasks are scheduled.
- When a day reaches its limit → new tasks roll over to the next working day.
- "selesai" does not insert a row into `ai_usage`.
- "Besok sore kerjain laporan 2 jam" ("Work on the report tomorrow afternoon for 2 hours") → one task, scheduled tomorrow afternoon.
- "Deadline-nya jadi Jumat" ("Move the deadline to Friday") → updates the existing task instead of duplicating it.
- "Ingetin aku ngerjain itu" ("Remind me to do that") without context → Schenary asks a clarifying question.
- A block left uncompleted → automatically rescheduled and notification level escalates.
- Task updated on phone → open laptop view updates automatically.
- Completed on phone → reminders on laptop stop.
- Azure disabled → replies still speak via device fallback.
- VNs from both Chrome on laptop and iPhone transcribe to text.
- Tested on a real phone: install, record, spoken reply, and notifications while the app is closed.
