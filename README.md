# Farfield Slack B-Roll — Scene 4

A 20-second animated Slack UI B-roll built with HTML + GSAP for the Farfield YouTube ad.

## What it shows

1. Slack card slides up from the bottom
2. Camera zooms into the channel column (rail + sidebar fade out)
3. **Morgana's message** types out — `/signup` blank screen incident
4. **Jonathan's message** types out — pings `@Farfield`
5. **👀 reaction** pops onto Jonathan's message (Farfield reacts)
6. **"Farfield is typing…"** indicator with animated dots
7. Thread panel slides in, camera pans to it
8. Jonathan's thread request types out
9. Farfield "working on it" spinner card
10. Full **RCA response** wipes in line by line (typewriter)

## File structure

```
farfield-slack-broll/
├── compositions/
│   └── slack_v2.html      ← main composition (20s GSAP timeline)
├── assets_v2/
│   ├── av_morgana.png
│   ├── av_jonathan.png
│   ├── av_natalie.png
│   ├── av_derick.png
│   └── workspace_icon.png
├── logo.png               ← Farfield app icon
├── bg_scene4.png          ← background texture
└── README.md
```

## Running locally

Open `compositions/slack_v2.html` directly in a browser — it auto-plays and loops.

For frame-accurate rendering inside HyperFrames, the timeline is registered on `window.__timelines["slack-v2"]`.

## Tech

- **GSAP 3.14** (CDN) — all animation
- No build step, no dependencies beyond GSAP
- 1920×1080, 20s duration
