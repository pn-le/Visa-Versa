# Visa-Versa 🛂

A playful dating-app concept demo where Americans and internationals swipe across borders. Profiles are styled as **passports** — complete with country flags, a citizenship field, a "net worth" customs stamp, an income line, and a real machine-readable-zone (MRZ) strip along the bottom. Match someone and you get a mutually-approved **entry visa**.

> ⚠️ For entertainment only. Income/citizenship are gag fields. No real borders were crossed.

## Run it

It's a single self-contained file — no build step, no dependencies (fonts load from Google Fonts).

```bash
open index.html
```

Or serve it:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Controls

- **Drag** a card, or use the **✕ / ♥** buttons, or **← / →** arrow keys
- **⤿** shuffles and reopens the deck
- A like has a chance to trigger an **"It's Visa-Versa!"** match with a stamped visa

## Stack

Plain HTML/CSS/JS. Playfair Display + Share Tech Mono for the passport aesthetic.
