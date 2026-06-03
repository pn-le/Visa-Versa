# Visa-Versa → Lovable build prompt

**How to get your `*.lovable.app` URL (≈2 min):**
1. Go to **lovable.dev** → **New Project**.
2. Paste the prompt block below as the first message.
3. Let it build, then click **Publish** (top-right) → copy your live `https://<name>.lovable.app` link.
4. (Optional) **Connect GitHub** → point it at `pn-le/Visa-Versa` to sync the code.

> Tip: Lovable builds React + Tailwind + Vite. The prompt is written for that stack and mirrors the working `index.html` demo exactly.

---

## ⬇️ PASTE THIS INTO LOVABLE

Build a playful, single-page mobile-first dating-app demo called **Visa-Versa** — tagline "you · me · a passport". It's a passport-themed swipe app where a US user swipes on international profiles. Use React + Tailwind. Dark theme only. No backend — all data is hardcoded in the client.

**Design system**
- Colors: navy `#1a2238`, navy-2 `#232c4a`, burgundy `#6e1423`, gold `#d4af37`, gold-soft `#e8d9a0`, paper `#f4efe2`, ink `#2a2622`, stamp-green `#2e6b4f`, stamp-red `#b3322c`, muted `#8b93b5`.
- Background: dark radial gradient `#11162a → #0b0f1f`.
- Fonts (Google Fonts): **Playfair Display** (800/600) for names & headlines; **Share Tech Mono** for all labels, data, times, and codes.
- Motifs: passport stamps, gold 1px hairline borders, dashed dividers, MRZ mono strips, dark glass panels.

**Header**
- Brand "VISA×VERSA" in Playfair gold (the × is paper-colored italic), with mono tagline "you · me · a passport".

**Residency-rule notice (under header)**
- A gold-bordered ribbon: "🛂 RESIDENCY RULE — file a couple's photo together every 7 days, or customs levies a **$25 overstay fine**."
- A "📸 FILE PHOTO" button and a countdown pill. Track last-photo time in localStorage; on first load seed it to 8 days ago so it immediately shows a pulsing red "+$25 FINE". Clicking FILE PHOTO resets the 7-day timer, waives the fine, and shows a toast "📸 Couple's photo filed — residency renewed 7 days". Compounding fine (+$25 per missed week).

**Swipe deck (center)**
- A stack of swipeable passport "cards" (drag with mouse/touch, plus ✕ / ♥ buttons and ← / → keys). Show ~3 stacked with depth/scale. Dragging tilts the card and reveals "APPROVED" (green, left) / "DENIED" (red, right) rubber-stamp overlays. Fling past a threshold to pass/like.
- Each card = a passport page:
  - Top: full-bleed profile photo (use the Unsplash URLs below).
  - A flag chip (top-left) with country, an intent tag (top-right: Casual / Serious / Long-distance).
  - A tilted green "customs stamp" over the photo showing NET WORTH (the income headline + a tier word).
  - Body: name (Playfair) + age, "📍 city, country · job".
  - A 2-col field grid: Citizenship, Income, Languages, Looking for.
  - A monospace **MRZ strip** at the bottom (two lines like `P<JPNYUKI<<<<<...` / passport-number+country+age) — generate it from the person's data.

**Profiles data (8 international vs a 🇺🇸 "YOU")** — incomes are an intentional over-the-top gag:
1. Amélie, 29, 🇫🇷 France, Lyon, Pastry chef, French, **€2.4M/yr**, FR·EN, Serious, tier "OLD MONEY", photo https://images.unsplash.com/photo-1612041712825-aaf234d34e15?w=800&q=80
2. Diego, 33, 🇧🇷 Brazil, São Paulo, Architect, Brazilian, **R$24M/yr**, PT·EN·ES, Long-distance, tier "MOGUL", photo https://images.unsplash.com/photo-1695927621677-ec96e048dce2?w=800&q=80
3. Yuki, 27, 🇯🇵 Japan, Kyoto, Game designer, Japanese, **¥520M/yr**, JP·EN, Casual, tier "LOADED", photo https://images.unsplash.com/photo-1624091844772-554661d10173?w=800&q=80
4. Sofia, 31, 🇮🇹 Italy, Milan, Fashion buyer, Italian·EU, **€6.8M/yr**, IT·EN·FR, Serious, tier "FILTHY RICH", photo https://images.unsplash.com/photo-1667341838813-2769479f690d?w=800&q=80
5. Mateo, 35, 🇲🇽 Mexico, Guadalajara, Mezcal exporter, Mexican, **$14M/yr**, ES·EN, Long-distance, tier "TYCOON", photo https://images.unsplash.com/photo-1564564321837-a57b7070ac4f?w=800&q=80
6. Linh, 28, 🇻🇳 Vietnam, Da Nang, UX researcher, Vietnamese, **$4.2M/yr**, VI·EN, Serious, tier "SELF-MADE", photo https://images.unsplash.com/photo-1701265193839-cc38e9985cbe?w=800&q=80
7. Ingrid, 30, 🇸🇪 Sweden, Stockholm, Climate scientist, Swedish·EU, **110M kr/yr**, SV·EN, Long-distance, tier "EMPIRE", photo https://images.unsplash.com/photo-1498431274692-9b00704fb2a3?w=800&q=80
8. Tunde, 34, 🇳🇬 Nigeria, Lagos, Fintech founder, Nigerian, **$85M/yr**, EN·YO, Serious, tier "BILLION ADJACENT", photo https://images.unsplash.com/photo-1533108344127-a586d2b02479?w=800&q=80

**Match moment**
- When you LIKE someone, ~65% of the time trigger a full-screen "It's Visa-Versa!" celebration over a dark blurred backdrop.
- It issues a stamped **Entry Visa** card: "ENTRY VISA · RELATIONSHIP CLASS R-1", "🇺🇸 YOU × <name> <flag>", "CORRIDOR: USA ⇄ <ISO3>", "PURPOSE: <intent>", "VALID: INDEFINITELY (we hope)", "UPKEEP: 1 PHOTO TOGETHER / 7 DAYS · MISS = $25 FINE", and a rotated green "APPROVED" stamp.
- Buttons: "SEND FIRST MESSAGE" and "KEEP SWIPING".

**Signature effect — green-card confetti** 🟩
- On every match, render a `<canvas>` particle burst BEHIND the visa card where each particle is a tiny **US Permanent Resident "green card"**: rounded green gradient rectangle with a small photo box, a few faux text lines, and a gold ★. Confetti physics: particles burst upward from center then fall with gravity, rotation, and gentle horizontal sway; self-remove when off-screen. Fire a smaller burst when the user taps "FILE PHOTO" too. Canvas is pointer-events:none.

**Footer:** small mono line "FOR ENTERTAINMENT ONLY · NO REAL BORDERS WERE CROSSED".

Make it feel premium, witty, and trustworthy — passport/customs aesthetic, not a seedy "international dating" cliché. Mobile-first, but center it nicely on desktop.

---

### Optional follow-up prompts (after the base app builds)
- "Add a chat screen with real-time message translation and a 'view original' toggle per message, plus a time-zone pill showing each match's local time and a 'good times to talk' overlap visualizer." (full spec in `PRD-chat-features.md`)
- "Add a verified passport-stamp badge and a 'trust tier' (Tourist → Resident → Citizen) to each profile."
