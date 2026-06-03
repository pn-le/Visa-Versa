# Visa-Versa — Feature PRD: Chat Translation + Time-Zone Awareness
### Built for Pencil — design the screens below as mobile artboards (390 × 844, iPhone)

> Two features for the **chat** experience: (1) real-time message translation with a "view original" toggle, and (2) time-zone awareness so two people 6,000 miles apart know when the other is awake. Both must feel native to the passport theme.

---

## 0 — Design system (match the app exactly)

**Colors**
- Navy `#1a2238` · Navy-2 `#232c4a` · Burgundy `#6e1423`
- Gold `#d4af37` · Gold-soft `#e8d9a0` · Paper `#f4efe2` · Ink `#2a2622`
- Stamp-green `#2e6b4f` · Stamp-red `#b3322c` · Muted `#8b93b5`

**Type**
- **Playfair Display** (800/600) — names, headlines
- **Share Tech Mono** — all UI labels, times, codes, metadata

**Motifs** — passport stamps, dashed divider lines, MRZ mono strips, gold 1px hairline borders, dark glass panels (`backdrop-blur`).

**Background** — dark radial gradient `#11162a → #0b0f1f`. Cards/bubbles sit on top.

---

# FEATURE 1 — In-chat real-time translation

**User value:** language never blocks the conversation. Messages arrive already in your language; you can peek at the original anytime.

### Screen: Chat thread
```
┌─────────────────────────────────────────┐
│ ‹  🇯🇵 Yuki  · Kyoto 11:42 PM 🌙   ⋮     │  header (navy glass, gold hairline)
│      🌐 Auto-translating · JP→EN          │  translation status ribbon
├─────────────────────────────────────────┤
│  ┌───────────────────────────────┐       │
│  │ Good morning! Did you sleep    │  ← their bubble (paper, ink text)
│  │ well?                          │       │
│  │ 🌐 translated from Japanese    │  ← source tag (mono, muted)
│  │ ↶ view original                │  ← per-message toggle (gold link)
│  └───────────────────────────────┘       │
│                                           │
│        ┌───────────────────────────────┐ │
│        │ I did! It's evening here 😄    │ │ → your bubble (navy, gold text)
│        └───────────────────────────────┘ │
│                                           │
│  ┌───────────────────────────────┐       │
│  │ おはよう！よく眠れた？          │  ← ORIGINAL shown (italic) after toggle
│  │ ▲ show translation             │       │
│  └───────────────────────────────┘       │
├─────────────────────────────────────────┤
│  🌐  [ Type a message…            ]  ➤   │  composer
└─────────────────────────────────────────┘
```

### Components Pencil should build (as reusable nodes)
1. **Chat header** — back chevron, flag + name (Playfair), time-zone pill (see Feature 2), overflow `⋮`.
2. **Translation status ribbon** — thin bar under header: `🌐 Auto-translating · JP→EN`, with a toggle to turn auto-translate off globally.
3. **Their bubble** (incoming) — paper `#f4efe2`, ink text, radius 16 (sharp bottom-left), max-width 78%.
   - **Source tag** row: globe + `translated from Japanese` (mono 9px, muted).
   - **Per-message toggle**: `↶ view original` / `▲ show translation` (gold link, mono 10px).
4. **Your bubble** (outgoing) — navy `#232c4a`, gold-soft text, radius 16 (sharp bottom-right). No translation tag.
5. **Original-text variant** — same bubble, original language text in *italic*, slightly dimmer, with a faint gold left-border to signal "raw".
6. **Composer** — dark glass field, globe affordance (your outgoing text auto-translates to their language on send), gold send button.

### States to design (one frame each)
- **A. Translated (default)** — their message in your language + source tag + `↶ view original`.
- **B. Original shown** — same message swapped to original script + `▲ show translation`.
- **C. Translating…** — shimmer/skeleton in the bubble with a `🌐 translating…` mono label.
- **D. Untranslatable / failed** — bubble shows original + small notice `⚠ couldn't translate — showing original`.
- **E. Auto-translate OFF** — ribbon greyed, bubbles show original by default with a `🌐 translate` link per message.

### Microcopy
- Ribbon on: `🌐 Auto-translating · JP→EN` · off: `Translation off · tap to enable`
- Per message: `translated from Japanese` / `view original` / `show translation`
- Failure: `Couldn't translate — showing original`

---

# FEATURE 2 — Time-zone awareness ("good times to talk")

**User value:** you instantly know their local time, whether they're awake, and the best window to actually talk live.

### Where it appears (design all three)
1. **Chat header pill** — `Kyoto 11:42 PM 🌙` (moon when it's their night, sun ☀️ when day). Tap → opens the overlap sheet.
2. **Profile card section** — a "WHERE & WHEN" block with their local time + your overlap.
3. **"Best time to talk" overlap sheet** (the hero screen).

### Overlap sheet
```
┌─────────────────────────────────────────┐
│  GOOD TIMES TO TALK            ✕         │  Playfair heading
│  You (Boston) ⇄ Yuki (Kyoto · +14h)     │  mono subtitle
│                                           │
│  YOU   12a ▁▁▁▁▆▆▆▆▆▆▆▆▆▆▆▆▆▆▁▁ 11p     │  24h awake strip (gold)
│  YUKI  12a ▆▆▆▆▆▁▁▁▁▁▁▁▁▁▆▆▆▆▆▆ 11p     │  24h awake strip (green)
│        └──── overlap highlighted ────┘    │  overlap band glows gold
│                                           │
│  ✦ BEST WINDOW                            │
│  7:00–9:00 AM your time                   │  big Playfair
│  = 9:00–11:00 PM for Yuki                 │  mono
│                                           │
│  [ 🔔 Remind me at the next window ]      │  gold button
│  Notifications pause during Yuki's night  │  reassurance line
└─────────────────────────────────────────┘
```

### Components
1. **Time-zone pill** — flag + city + local time + day/night icon. Variants: **day** (sun, gold text), **night** (moon, dim/blue text).
2. **Awake strip** — a 24-hour horizontal bar; filled segments = awake hours, empty = asleep. Two stacked strips (You = gold, Them = green).
3. **Overlap band** — the intersecting hours, highlighted with a glowing gold underline + label.
4. **Best-window callout** — Playfair time range + mono equivalent in their TZ + a `✦` stamp.
5. **Reminder button** + **quiet-hours note** ("Notifications pause during their night").

### States
- **In overlap now** — pill ring pulses green, sheet shows `🟢 You're both awake — say hi`.
- **They're asleep** — pill shows moon + dim; sheet shows `Yuki is asleep · next window in 6h`.
- **Edge of window** — `⚠ window closes in 20 min`.

### Microcopy
- Pill: `Kyoto 11:42 PM 🌙`
- Sheet title: `GOOD TIMES TO TALK`
- Best window: `7:00–9:00 AM your time` / `= 9:00–11:00 PM for Yuki`
- Reminder: `🔔 Remind me at the next window`
- Quiet hours: `Notifications pause during Yuki's night`

---

## Frames to create in Pencil (artboard checklist, 390 × 844 each)

| # | Frame | Feature |
|---|-------|---------|
| 1 | Chat thread — translated (default) | Translation A |
| 2 | Chat thread — original shown | Translation B |
| 3 | Chat thread — translating shimmer | Translation C |
| 4 | Chat thread — translate failed | Translation D |
| 5 | Chat thread — auto-translate OFF | Translation E |
| 6 | Chat header — time-zone pill (night) | TZ |
| 7 | Chat header — time-zone pill (day, in overlap) | TZ |
| 8 | "Good times to talk" overlap sheet | TZ hero |
| 9 | Profile — "WHERE & WHEN" section | TZ |

**Reusable components to define first:** Their bubble, Your bubble, Source tag, Translation ribbon, Time-zone pill (day/night), Awake strip, Overlap band, Composer, Primary gold button.

---

### Notes for the designer
- Keep all times, language codes, and labels in **Share Tech Mono**; names and big moments in **Playfair Display**.
- Dark theme only. Bubbles are the lightest surfaces on screen.
- Lean on passport motifs sparingly in chat — a hairline gold border and the mono labels carry the theme; don't clutter the conversation.
