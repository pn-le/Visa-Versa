# Visa-Versa — Product Requirements Document
### (Slide-ready — each section below maps to one slide)

> **One-liner:** A dating app for cross-border love. Profiles are passports, matches issue a visa, and it's literally raining green cards when you connect.

---

## Slide 1 — Title
**VISA × VERSA**
*you · me · a passport*

A global dating app where Americans and internationals swipe across borders.
Tagline: **"Passports, not borders."**

---

## Slide 2 — The Problem
Domestic dating is a solved problem — matching and chat are commodities.
**International dating is not.** The hard parts are unsolved and ugly:
- 🛂 **Trust at a distance** — is this person 6,000 miles away even real?
- 💬 **Language** — the conversation dies in translation.
- ⚠️ **Scams** — romance fraud is a **$1.3B+/yr** problem; the category is full of it.
- 🌍 **Logistics** — time zones, intent mismatch, "are we serious or not?"

---

## Slide 3 — The Bet
> We win on **trust and communication**, not swipe volume.

The category leaders monetize the sleaze. We delete it — and make crossing a border feel *safe, fun, and legible*.

---

## Slide 4 — Target Users
- **Primary:** adults 25–45 open to long-distance, willing to eventually travel to meet.
- **Two-sided marketplace:** US-based users ⇄ users in launch corridors.
- **Launch corridors (pick 1–2):** US⇄Vietnam, US⇄Brazil, US⇄Mexico, US⇄Philippines — chosen on ID-verification coverage + translation quality + demand.

---

## Slide 5 — The Experience: Passport Profiles
Every profile is a **passport page**:
- 🏳️ Country flag + intent tag (Casual / Serious / Long-distance)
- 🛂 Citizenship, income, languages, "looking for"
- 🟢 A "net worth" customs stamp (playful, opt-in)
- 🔡 A real machine-readable-zone (MRZ) strip along the bottom
- Swipe to **Approve** ✓ or **Deny** ✕ entry.

---

## Slide 6 — The Magic Moment: "It's Visa-Versa!"
On a mutual match:
- A celebratory **"It's Visa-Versa!"** screen issues a stamped **Entry Visa** (`USA ⇄ BRA · APPROVED`).
- 🟩 **It rains green cards** — confetti, but every particle is a tiny Permanent Resident card.
This is the shareable, screenshot-able hook.

---

## Slide 7 — Trust Layer (the real differentiator, build first)
- **Tiered verification:** phone → government-ID check → liveness selfie matched to ID. Verified badge requires all three.
- **Behavioral fraud detection:** flags copy-paste messages, off-platform pushes, money requests, IP/location mismatch.
- **"Move slow" friction:** no money/gift requests allowed; contact-info exchange rate-limited early; anyone soliciting payment or immigration help is auto-flagged for review.

---

## Slide 8 — Communication Across the Gap
- 💬 **In-chat real-time translation**, with a tap to view the original.
- 🕐 **Time-zone aware:** local time on profiles; "good times to talk" surfaced; notifications respect sleep.
- 🎙️ **Async-friendly:** voice notes + video, because live overlap windows are short.

---

## Slide 9 — Keeping It Real: The Residency Rule
A playful commitment mechanic that doubles as anti-catfishing:
- Couples must **file a photo together every 7 days**.
- Miss the window → customs levies a **$25 "overstay fine."**
- Renew on time → residency stays valid. Keeps matches active, honest, and present.

---

## Slide 10 — Matching
- **Intent-first:** casual / serious / long-distance-committed shown upfront so expectations align.
- **Distance is a feature, not a penalty:** filter *for* the regions, cultures, and languages you want — framed around interest, not acquisition.

---

## Slide 11 — Business Model
- **Subscription** for premium trust + communication (verification fast-lane, unlimited translation, region filters).
- **No pay-to-message, no pay-per-gift** — the things scammy incumbents monetize are exactly what we ban.
- Cost note: full KYC runs ~$1–3/user — pricing must absorb the verification tax.

---

## Slide 12 — Metrics That Matter
- Verified-match rate
- Scam reports per 1,000 matches (lower = moat)
- US-side retention (the hard side of the marketplace)
- Cross-corridor reply rate
- Weekly-photo compliance (engagement + authenticity proxy)

---

## Slide 13 — Status & Ask
- ✅ **Working prototype built** (passport swipe deck, match visa, green-card confetti, residency-rule fine, ethnicity-accurate profiles).
- **Next:** lock launch corridor, wire KYC vendor, ship translation, define un-verified user state.
- **The ask:** [funding / pilot users / corridor partner — fill in].

---

### Design notes for the deck
- **Palette:** passport navy `#1a2238`, burgundy `#6e1423`, gold `#d4af37`, parchment `#f4efe2`, permanent-resident green `#2e6b4f`.
- **Type:** Playfair Display (headlines) + Share Tech Mono (data/MRZ).
- **Motifs:** passport stamps, boarding-pass strips, MRZ text, green-card confetti, "APPROVED" rubber stamps.
- **Vibe:** premium, witty, trustworthy — *not* the seedy "international dating" cliché.
