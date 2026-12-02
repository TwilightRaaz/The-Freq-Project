<p align="center">
  <img src="banner.svg" alt="THE FREQ PROJECT — Acoustic Frequency Lab" width="100%" />
</p>

<h1 align="center">THE FREQ PROJECT</h1>

<p align="center">
  <strong>The browser is a frequency laboratory.</strong><br/>
  Every tone is synthesized live with the Web Audio API — no audio files, no servers, no accounts.
</p>

<p align="center">
  <code>01 BINAURAL BEATS</code>&nbsp;&nbsp;<code>02 SOUND HACKS</code>&nbsp;&nbsp;<code>03 BIO-ACOUSTICS</code>
</p>

---

> **THE FREQ PROJECT** is a small, honest acoustic frequency lab that runs entirely in your browser.
> It turns binaural-beat science, physical speaker resonance and high-frequency tones into something
> you can actually press a button on — with plain-language notes that tell you what each tone *is*,
> what the evidence does and doesn't say, and how to use it safely. No mysticism, no "proven to cure".

## What's inside

### `01` — BINAURAL BEATS
Five brainwave templates — **DEEP FOCUS** (Gamma · 40 Hz), **ALERT FLOW** (Beta · 18 Hz), **CALM & RELAXED** (Alpha · 10 Hz), **DEEP MEDITATION** (Theta · 6 Hz) and **DEEP SLEEP** (Delta · 2 Hz) — each with honest usage notes and safety lines, plus a custom carrier (50–1000 Hz) and target beat (0.5–50 Hz) deck, **ISOCHRONIC pulse mode** (mono, no headphones required), frequency glide, and a synthesized soft brown-noise layer.

> True binaural beats need **stereo headphones** — the effect comes from different frequencies in each ear. ISOCHRONIC mode needs no headphones at all.

### `02` — SOUND HACKS
Physical acoustics, web-verified:

| Preset | What it is |
| --- | --- |
| **165 Hz** | Water Eject — the Apple Watch principle (water only; lint needs a brush) |
| **240 Hz** | Candle Snuffer — the real air-jet trick (phones can't push 50 Hz meaningfully) |
| **70–400 Hz** | String Resonance — nearest-note readout, ±1 Hz is real |
| **200–1000 Hz** | Cymatics — salt/water on a plate; find *your* speaker's resonant frequencies |
| **400–900 Hz** | Wine Glass Finder — match the ping, don't expect shattering |
| **20 Hz → 20 kHz** | Full Sweep — ~15 s one-shot with SUB/BASS/LOW-MID/MID/PRESENCE/AIR phase readout |
| **Bench Lab** | Custom Frequency Lab (1–20 000 Hz) · White/Pink noise · Octave Ladder · L/R channel check |

### `03` — BIO-ACOUSTICS
- **SIGNAL MODE** — `CONTINUOUS` (flat) · `PULSE` (5 Hz soft-gated) · `WARBLE` (sine ±1.5 kHz @ 4 Hz)
- **4 verified presets** — **15,000 Hz** Squirrel/Rabbit · **16,000 Hz** Dog Trainer · **17,400 Hz** Teen vs Adult · **18,500 Hz** Cat Orient
- **SPEAKER CHECK** — a ~2 s mic-verified probe that tells you whether *your* phone actually emits 17.4 kHz (many roll off above ~15–16 kHz — silence can mean hardware, not hearing)

## How to use it

1. **Open the app** — you'll land on the home screen. Pick a module.
2. **Arm a preset** — tap any card. The readout arms instantly; nothing plays yet.
3. **Press START** — the transport bar (pinned at the bottom) goes live, the scope trace moves, and the output level shows in dBFS.
4. **Press STOP** — always one tap, everywhere. While a deck is playing you can even stop from the home screen.
5. **Adjust the volume** — speaker toggle or the 0–100 slider, persisted between visits. Sleep timer fades everything out gently after 15/30/60 min.
6. **Read the scope** — `WAVE` for the time-domain trace (flat signal colour), `FFT` for the spectrum (modulation colour). `OUT` shows dBFS; `SPL` is an opt-in mic rough estimate — labelled uncalibrated.
7. **<kbd>Esc</kbd>** — back to the home screen, any time.

**Tips that actually matter**

- Brainwave deck: use headphones (or flip to ISOCHRONIC mono), moderate volume, no multitask-movies — it's a background layer, not a speaker test.
- Sound Hacks: max-ish volume is the point for water/flame tricks — keep bursts short, keep kids and pets out of the cone path.
- Bio-Acoustics: keep volume moderate — you “can't hear” the top octaves, but your ears still take the exposure. Run SPEAKER CHECK before trusting any of it.
- Ultrasonic tones fatigue fast, dogs and cats hear *everything* you emit, and more dB ≠ more effect.

## Notes & safety, stated plainly

- This is **not medical advice or treatment**, and no tone here is a cure, a repeller, a deterrent or a trainer.
- Anything with a dog, cat, or child nearby: keep the volume sane. They hear the high tones better than you do.
- STOP is always one tap away. Sleep fade-out exists so you don't have to think at 2 AM.
- Everything runs on-device. No analytics, no accounts, no tracking, no network calls after load.

## Tech

**Vite · TypeScript · vanilla DOM · Web Audio API** — zero runtime dependencies. Self-hosted OFL fonts (JetBrains Mono, Space Grotesk — see `FONTS-LICENSE.txt`). JS **≈ 17.5 KB gzip**, CSS ≈ 4 KB gzip. Works offline once loaded. Mobile-first, older Android friendly, 390×844 single column.

```bash
npm install
npm run dev       # dev server
npm run build     # type-check + production build → dist/
node verify-p4.mjs  # headless-browser acceptance suite (and verify-p2/p3)
```

The deployed site is the static `dist/` output — this repo **is** the deployable site (GitHub Pages: *Deploy from a branch → main → / (root)*).

## Who made this

**Raaz** — conceived, designed, built and shipped THE FREQ PROJECT, end to end.

- Product, engineering, copy, verification — **Raaz**
- Design direction: **Functional Industrial Instrument** — dark canvas, hairline borders, signal orange, modulation amber, zero decoration
- Type: JetBrains Mono (numerics) and Space Grotesk (labels), both SIL Open Font License 1.1

No AI-slop claims here, just an honest one: if you like the tool, share it — that's the whole marketing department.

---

<p align="center">
  <strong>THE FREQ PROJECT</strong><br/>
  Acoustic Frequency Lab<br/>
  <sub>BUILT BY RAAZ</sub>
</p>
