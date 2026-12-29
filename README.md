# Zahlenrad 0–100 — Offline German Numbers Smartboard App

A single-file, **100% offline** interactive web app for teaching and practicing German numbers from **0 to 100** — designed for touch smartboards (**Windows & Pardus ETAP**), laptops, and classroom use with **zero external dependencies**.

> **Live Demo (after enabling GitHub Pages):** https://yusuf127aras.github.io/zahlenrad-de/

## Key Features

- **Single-File & 100% Offline**: Everything (HTML, CSS, Vanilla JS, Canvas wheel, Web Audio synthesizer, inline SVG icons, and translations) lives in one `index.html` file. No CDN, no external fonts, no audio assets, no build step, no `localStorage`, no network requests.
- **Older & Restricted Browser Safe**: Hardened for school computers and **Pardus ETAP (FATİH Smartboard)** browsers over `file:///` (no ES modules, no `??` / `?.`, no `aspect-ratio` dependency, guarded `AudioContext` / `speechSynthesis` / vendor-prefixed `Fullscreen API`).
- **3 Interactive Modes**:
  1. **`Lernmodus` (Learn)**: Full 10×10 interactive number board (`0–100`) with instant color-coded morphology (**ones in blue**, `und` in gray, **tens in orange**), reading-direction arrows (`← Erst Einer, dann Zehner`), and toggleable reveal/hide.
  2. **`Prüfungsmodus` (Quiz)**: Dynamic HTML5 Canvas wheel whose slice count matches the exact remaining pool (`0–20`, `21–100`, `0–100`, `Stolpersteine`, `Fehler wiederholen`), smooth ease-out physics, center hub live & winning number display, optional `5 s / 10 s` countdown with a 1-second synthesized melody, `Richtig / Falsch` scoring, screen-edge glow feedback, and history log.
  3. **`Übung` (Practice)**:
     - **`Schreiben` (Write)**: Type numbers in German with touch-friendly **`ß`, `ü`, `ö`, `ä`** buttons. Accepts both `hundert` and `einhundert` for `100`.
     - **`Zahl finden` (Find Number)**: Reverse mode on the 0–100 grid to fix classic inversions like `47` vs `74`.
- **100% Accurate Linguistic Engine (`0–100`)**: Deterministic converter handling all German exceptions (`null`, `eins`/`ein`, `elf`, `zwölf`, `sechzehn`, `siebzehn`, `dreißig`, `sechzig`, `siebzig`, `sechsundsechzig`, `siebenundsiebzig`, `hundert` / `einhundert`) with targeted grammar tips for the 19 critical numbers.
- **20 Mother-Tongue Helper Languages**: German always stays primary while parenthetical labels, hints, shortcuts, and grammar tips switch live between:
  `TR · EN · ES · FR · AR · RU · UK · PL · IT · PT · ZH · HI · JA · KO · NL · FA · RO · EL · ID · VI`
- **Built-in Web Audio API Sound Effects & Optional TTS**: Synthesized wheel tick, landing chime, `Richtig` chord, soft `Falsch` cue, and 1-second timer melody. Uses `window.speechSynthesis` (`de-DE`) if installed on the system; fails gracefully if unavailable.
- **Light & Dark Themes**: Clean high-contrast Instagram-inspired dark (default) and light themes plus Fullscreen support.

## Keyboard Shortcuts

| Mode | Keys | Action |
|---|---|---|
| **Lernmodus** | `←` / `→` / `↑` / `↓` | Navigate grid (`±1` / `±10`) |
| **Lernmodus** | `Enter` | Reveal / hide answer |
| **Prüfungsmodus** | `Space` | Spin wheel |
| **Prüfungsmodus** | `Enter` | Reveal answer |
| **Prüfungsmodus** | `G` / `→` | Mark `Richtig` |
| **Prüfungsmodus** | `R` / `←` | Mark `Falsch` |
| **Übung — Schreiben** | `Enter` | Check / Next |
| **Übung — Zahl finden** | `Enter` / `Space` | Next (after answering) |

## Offline Usage

1. Download `index.html` (or copy it to a USB flash drive).
2. Double-click to open directly in Chrome, Edge, Chromium, or Firefox — no internet, server, or admin rights needed.
3. Click **`Vollbild`** in the top-right corner for classroom smartboards.

## License

MIT License — © 2026 Yusuf Aras
