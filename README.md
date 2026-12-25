# Canvas OLED Screen Crack & CPS Overdrive Clicker Demo

A zero-dependency, single-file HTML5 Canvas + procedural Web Audio API demo showcasing two interactive browser physics toys:

1. **OLED Phone Screen Crack** — Interactive spiderweb glass fracture generator with flickering RGB dead-pixel glitch bars, expanding purple-black OLED ink bleed, and high-pass filtered procedural glass-break audio.
2. **Big Red CPS Overdrive Button** — 3D depressed dome button with live Clicks Per Second (CPS) tracking, heat overdrive gauge (triggers Meltdown shockwaves at 85%+), and pitch-ramped procedural Web Audio click synthesis.

**[Live Interactive Demo (GitHub Pages)](https://yhlzluo.github.io/canvas-screen-crack-and-clicker-demo/)**

## Why This Repo Exists

This lightweight MIT demo extracts the Canvas fracture rendering and procedural Web Audio click synthesis powering **[VentNow](https://ventnow.top/)** — a free, zero-signup virtual rage room featuring **52 browser-local physics smash and tactile toys**.

Related live toys & technical specs:
- [Phone, Laptop & Watch Screen Crack Simulator](https://ventnow.top/tools/phone-crack/)
- [Big Red Stress Button & CPS Overdrive Clicker](https://ventnow.top/tools/stress-clicker/)
- [Break Car Windshield, Mirror & Phone Screen Guide](https://ventnow.top/guides/break-windshield-mirror-and-phone-screen-online-guide/)
- [50+ Browser Rage Room Toys — Engine Specs & Comparison Table](https://ventnow.top/guides/50-browser-rage-room-toys-specs-and-comparison/)

## Key Implementation Details

- **Single self-contained `index.html` (< 12 KB raw)**: Zero external JS frameworks, zero audio files, zero build step.
- **Procedural Web Audio synthesis**: Glass cracks use an exponentially decaying white-noise buffer routed through a randomized `BiquadFilterNode` (`highpass`, 1.8–3.7 kHz); button clicks use a heat-scaled pitch sweep oscillator.
- **Mobile + Desktop unified input**: `touch-action: none` with Pointer Events + Spacebar support, capped at `devicePixelRatio <= 2` for steady 60 FPS on high-DPI phones.

## Run Locally

Open `index.html` directly in any modern browser, or run:

```bash
python -m http.server 8080
```

## License

MIT License — see [LICENSE](./LICENSE).
