# Design — Schenary

Principles: dark, calm, professional. Minimal text. One screen, one purpose.
Colors follow the Yieldex look (sampled from screenshots).

## 1. Colors

```css
:root {
  --bg:          #010911;
  --surface:     #07131A;
  --surface-2:   #0D1C22;
  --border:      rgba(255,255,255,.08);
  --text:        #E5E5E7;
  --text-2:      #AEB9B5;
  --text-3:      #768680;
  --green:       #62C06A;
  --green-light: #99E39E;
  --green-grad:  linear-gradient(180deg,#92DE97 0%,#57B860 100%);
  --on-green:    #06200B;
  --warning:     #E8B65A;
  --danger:      #EF7A72;
}
```

`--surface`, `--warning`, `--danger`, and `--on-green` are harmonized additions.

Rule: green is reserved for primary actions, active state, and completed state. Warning colors must always be paired with an icon.

## 2. Typography

```css
font-family: Inter, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
```

Load Inter via `next/font` (self-hosted, no external requests).

| Role | Size / weight |
|---|---|
| Screen title | 28px / 600, letter-spacing -0.02em |
| Task title | 16px / 500 |
| Body | 15px / 400 |
| Caption | 13px / 400, `--text-2` |

Clock digits use `font-variant-numeric: tabular-nums`.

## 3. Shape and spacing
- 4px grid; 20px screen padding; 12px gap between cards.
- Border radius: 16px cards, 999px pill buttons, 24px sheets.
- Cards: `--surface` + 1px border. No heavy shadows.
- Subtle green glow only on the microphone button.

## 4. Navigation
Bottom tabs (desktop: left sidebar): **Today · Schedule · Tasks · Settings** (*Hari Ini · Jadwal · Tugas · Atur*). Lucide icons.

## 5. Screens

### Onboarding (one-time)
Three steps, one question per screen:
1. Working days: seven chips (Mon–Sun).
2. Working hours: start–end range, **+ Range** button, "Apply to all days" toggle.
3. Daily limit: 1–10 hour slider, default 5.

### Today
```
Wed, Dec 23

┌─ Now ────────────────────┐
│ Lab report               │
│ 19:00 – 21:00            │
│ [ Start ]   [ Done ]     │
└──────────────────────────┘

Up next
  21:10  Review notes
  22:00  Reply to lecturer email

      [ ⌨ ]   ( 🎤 )
```

### Conversation sheet (appears after VN/text)
Transcript on the right, reply on the left with a replay button. Below it, a "Scheduled" card with **Edit** and **Cancel** buttons.

### Schedule
Daily timeline with a 7-day picker at the top. Completed blocks are dimmed; missed blocks have a `--warning` border.

### Tasks
List: Active / Done. Each row shows title, deadline, and a level indicator if previously missed.

### Settings
Working days and hours, daily limit, recurring busy times, quiet hours, reply voice (Gadis, speed, pitch, **Test voice**), notifications, token usage.

## 6. Microphone button
72px circle, `--green-grad`, `--on-green` icon, bottom center.

| State | Appearance |
|---|---|
| Ready | Mic icon |
| Recording | Pulsing ring, duration (max 0:60), cancel button |
| Processing | Thin spinner |
| Replying | Small waveform, tap to stop |

## 7. UI copy
1–2 word labels. No slogans, no explanatory paragraphs. Empty state: "Belum ada jadwal." ("No schedule yet.")

## 8. Motion and speed
- Transitions 150–200ms, animating `transform` and `opacity` only.
- Skeletons instead of full-screen spinners.
- No background animations, 3D, or decorative images.
- Respect `prefers-reduced-motion`.

## 9. Comfort and accessibility
- Minimum touch target: 44px.
- Visible keyboard focus (`--green-light` 2px outline).
- Respect iPhone safe area (`env(safe-area-inset-bottom)`).
- Dark theme only.

## 10. Desktop island (Tauri)

| State | Approximate size | Contents |
|---|---|---|
| Idle | 260 × 36 | green dot, title, time |
| Expanded | 380 × 140 | title, time, mic, Start, Done |
| Missed | 260 × 36 | `--warning` dot and border, pulses 3 times then settles |

Pill shape, `--bg` background, 1px border, anchored 8px from the top edge. Esc or clicking outside closes it.

## 11. PWA
`display: standalone`, `background_color` and `theme_color`: `#010911`, icons at 192px, 512px, and maskable.
