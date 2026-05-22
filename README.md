# RO Remote — Landing Page

Personal hackathon site for **RO Remote**: a private remote-control setup that
lets my iPhone control any one of the multiple Ragnarok Origin Classic instances
running on my Mac through BlueStacks, over my own LAN or Tailscale.

This repo only contains the marketing/explainer site. The host + iPhone app
sources live in a separate (private) project.

## Why this exists

My iPhone runs **one** Ragnarok Origin Classic at a time. My Mac runs **three**
BlueStacks instances side by side. RO Remote bridges them: stream whichever
Mac instance I want to the phone, with a landscape gamepad, on a network I
already own. No cloud phone. No public URL. No third party holding my login.

## Run locally

It's a single self-contained HTML file. No build step.

```
open index.html
```

Or serve it:

```
python3 -m http.server 8000
# then visit http://localhost:8000
```

## What's inside

- `index.html` — the entire landing page (CSS + JS inline)
- `sprites/` — classic RO sprite PNGs used for accents and parallax (see `sprites/README.md` for the catalog)

## License

Personal project. RO sprite assets © Gravity Co., used here non-commercially
for a personal hackathon showcase. Not affiliated with Gravity Co.
