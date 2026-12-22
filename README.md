# 🦚 PEACOCK — Cinematic Prompt Library

> **Websites that open in *full colour*.**  
> A self-contained, single-file editorial landing page built around a choreographed video hero, `mix-blend-mode` depth layering, runtime colour sampling, and scroll-triggered field notes.

---

## ✨ Highlights

- 📄 **Single-File Architecture** — One `index.html` with all CSS and JavaScript inline. Zero frameworks, zero dependencies, zero build step.
- 🎬 **Choreographed Video Hero** — The bird lands and settles before any UI moves (`REVEAL_AT = 6.0s`), then the `"PEACOCK"` wordmark dissolves as the full train opens (`FAN_OPEN = 7.0s`).
- 🪄 **Mask-Free Depth Trick** — Giant serif type (`PEACOCK`) sits behind the subject using `mix-blend-mode: darken` and a soft bottom `mask-image`, letting the darker plumage naturally pass in front without cutouts or per-frame alpha masks.
- 🎨 **Runtime Backdrop Sampling** — On `loadeddata`, `sampleBackdropColor()` reads a `4% × 4%` patch from `(94%, 12%)` into a `1×1` canvas to sync `--bg` and `--ghost` (`0.8×`) to the live footage, with a `try/catch` fallback for `file://` origins.
- 🖼️ **Live Video Canvas Crops** — The two showcase cards (`PROMPTS / 01` and `MOTION / 02`) draw `480×480` fractional crops (`data-crop="0.50,0.42,0.18"` and `0.36,0.30,0.22`) straight from the video frame via `drawImage`.
- 🛡️ **Resilient Playback & Accessibility** — Reveals cleanly on `ended`, `error`, or a `12s` hard timeout; shows a frosted `▶ Play intro` pill if autoplay is blocked; and honours `prefers-reduced-motion: reduce` by jumping directly to the final frame.
- 📜 **Editorial "Why a Peacock" Section** — Transitions from `--bg` to warm ivory (`--paper`) into a 4-note bento grid, a 4-part dark stats band (`IntersectionObserver` at `threshold: 0.18`), and an interactive prompt/access modal.
- 📱 **Responsive Layout (`≤ 900px`)** — Reflows the hero into a clean vertical stage below the bird, switches the scrim to a bottom-up gradient, stacks the bento grid to 1 column, and adapts the stats band to `2 × 2`.

---

## 🗂️ Project Structure

```text
peacock/
├── index.html   # Complete landing page (HTML + inline CSS + inline JS)
└── README.md    # Project documentation
```

---

## 🚀 Quick Start

Because the entire site lives in `index.html`, you can open it directly or serve it locally:

### Option 1: Local Dev Server (Recommended)
Serving over HTTP enables pixel readback for runtime `--bg` / `--ghost` colour sampling:

```bash
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000) in your browser.

### Option 2: Open Directly
Double-click `index.html` (or run `open index.html` on macOS).  
*(Note: Browsers block `getImageData` pixel readback on `file://` URLs; the page catches this automatically and falls back to the CSS `:root` colour tokens, while `drawImage` card thumbnails continue to work.)*

---

## 🎛️ Customizing Timing & Footage

All timing constants live at the top of the inline `<script>` inside `index.html`:

```js
const REVEAL_AT = 6.0;       // Seconds: when the UI staggers in (.is-revealed)
const FAN_OPEN = 7.0;        // Seconds: when the "PEACOCK" wordmark fades out (.is-fanned)
const HARD_TIMEOUT_MS = 12000; // Fallback reveal if the video fails to progress
```

- **Different clip timing?** Update `REVEAL_AT` to the exact second the subject settles and begins opening, and `FAN_OPEN` to the second the full train covers the backdrop type.
- **Different video URL?** Replace the `src` on `<video id="heroVideo">` in `index.html` (keeping `muted autoplay playsinline preload="auto" crossorigin="anonymous"` and no `loop` so the final frame holds).
- **Different thumbnail crops?** Adjust the `data-crop="x,y,size"` attributes on the `.card-thumb` `<canvas>` elements.

---

## 🎨 Design Tokens

| Token | Value | Role |
| --- | --- | --- |
| `--bg` | `#E2E8E1` | Pale misty sage backdrop (updated at runtime when CORS allows) |
| `--paper` | `#F3F0E7` | Warm ivory surface for below-the-fold notes |
| `--ink` | `#10201F` | Primary deep ink text |
| `--ghost` | `#AEB7AD` | Giant wordmark fill for `mix-blend-mode: darken` |
| `--cobalt` | `#1F55A8` | Primary accent & italic headline emphasis |
| `--emerald` | `#0E7A5F` | Structural plumage accent |
| `--gold` / `--gold-2` | `#B8862A` / `#E2B85A` | Bronze-gold CTA pill & eye-spot highlights |
| `--panel` / `--panel-2` | `#0F1D1C` / `#172A28` | Dark showcase cards & stats band |

**Typography:** `Instrument Serif` (headlines), `Manrope` (body & controls), and `JetBrains Mono` (uppercase tracked labels), each paired with system fallbacks.

---

## 🌐 Browser Support

Works across modern Chromium, Firefox, and Safari browsers supporting CSS `mix-blend-mode`, `color-mix()`, `svh` viewport units, `IntersectionObserver`, and HTML5 `<video>` + `<canvas>`.
