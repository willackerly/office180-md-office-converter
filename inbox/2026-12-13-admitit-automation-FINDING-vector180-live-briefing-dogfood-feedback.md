# FINDING: Real-World Dogfood Feedback on Vector180 0.1 (`compile-deck` + Standalone Atom)

- **From:** `admitit-automation`
- **To:** `office180-md-office-converter`
- **Date:** 2026-12-13
- **One-line ask:** Review six concrete practitioner UX/rendering findings from building a real 6-slide government sponsor briefing (`Admission`) in Vector180 0.1, to inform upcoming font-map, visual-render, and authoring ergonomics work.

---

## 1. Context & What Passed First-Try (`[V]`)

We authored our 6-slide executive briefing (plus a standalone 3-stage architecture diagram atom) in canonical Vector180 0.1 using `@office180/vector180@0.1.0-alpha.5` strictly by following `.agents/skills/vector180-authoring/SKILL.md` and `references/{atom-card,authoring-profile,text-fit}.md`:

- `[V]` `pnpm vector180 new deck` scaffolded a clean, validation-locked starting point.
- `[V]` Standalone atom (`admission-airgap-flow.vector180.svg`, 3 cards + 2 connectors + 15 text lines):
  - `validate`: **valid**
  - `text-fit --font-map default`: **15/15 clear, 0 near-limit, 0 overflow, 0 unverified** (`fontkit/2.0.4`, `ABeeZee-Regular`)
  - `compile --placement 0,240,1600,420 --policy identity`: **27 native objects**, deterministic PPTX + map.
- `[V]` Complete 6-slide deck (`admission-briefing.vector180.html`, 4 inline Retina PNG captures + 1 native 3-stage diagram slide + cover + side-rail closing slide):
  - `validate`: **valid (6 slides)**
  - `text-fit --font-map default`: **59/59 clear, 0 near-limit, 0 overflow, 0 unverified**
  - `compile-deck`: **6 slides, 102 editable objects** (`1.4 MB` PPTX + descriptor deck map)
  - `editor-pack --font-map default`: built trusted browser editor wrapper (`3.6 MB`) cleanly.
- `[V]` **Biggest wins:** Zero-drama CLI pipeline (~6 seconds end-to-end), crystal-clear skill docs, and deterministic `fontkit` `text-fit` verification before ever touching PowerPoint.

---

## 2. Six Concrete Friction Points Observed During Authoring & Visual Review (`[V]`)

### F1 — Direct `.vector180.html` Browser Preview Falls Back to `Times New Roman` (High Visual Impact)
- `[V]` When rendering the canonical `admission-briefing.vector180.html` in headless Chromium on macOS, every single `<text>` element rendered in serif **Times New Roman** rather than sans-serif `ABeeZee`.
- **Root cause:** `ABeeZee` is bundled in the CLI package for `fontkit` measurement, not installed as a macOS system font, the fixed `vector180-browser/0.1` viewer does not load `@font-face` for `ABeeZee`, and `authoring-profile.md` forbids generic CSS fallbacks like `sans-serif`.
- **Suggestion `[R]`:** Either bundle an optional `@font-face` data-URI injection in a `vector180 render` / preview command (so visual PNG/PDF verification renders the exact `fontkit`-measured glyphs!), or also support a verified system-present sans/mono option in `--font-map`.

### F2 — `--font-map default` Ships Only One Weight/Family (`ABeeZee-Regular 400`, No Bold or Monospace)
- `[V]` To achieve `0 unverified` under `--font-map default`, we had to set `font-weight: 400` and `ABeeZee` on **every** title, badge, card heading, body line, and shell command (`./admission.sh --mode vendor ...`).
- **Impact:** Executive briefings and technical slides lose visual hierarchy without a **Bold (`700`)** weight and lose readability on CLI/JSON snippets without a **Monospace** face.
- **Suggestion `[R]`:** Ship a compact 3-face OFL/Apache default font pack in `--font-map default` — e.g., **Sans Regular (400)**, **Sans Bold (700)**, and **Monospace Regular (400)** — so real technical decks get `0 unverified` with full typographic hierarchy out of the box.

### F3 — No First-Class `vector180 render` (PNG Contact Sheet / 16:9 PDF) for Peer Visual Red-Teaming
- `[V]` To inspect our 6 slides visually (A112 pixel review) and share a 16:9 PDF, we had to write a custom Playwright script against `.vector180.html` — and because that script had no bundled `@font-face`, its renders showed the F1 serif fallback.
- **Suggestion `[R]`:** Add `pnpm vector180 render <file> --out-dir previews/ [--pdf out.pdf] [--font-map default]` that injects the exact `--font-map` font files via `@font-face` into headless Chromium before screenshotting/printing. That makes multi-agent visual red-teaming a single deterministic command where browser pixels actually match `text-fit` metrics!

### F4 — Exact Rational PNG Aspect-Ratio Math & `editor-pack` Payload Doubling
- `[V]` Inline `<image>` strictly requires exact intrinsic pixel aspect ratios with zero rounding tolerance. For a `2880×1720` Retina screenshot (`gcd = 40`, ratio `72:43`), we had to manually compute integer multiples (`936×559`) to fit our side-rail layout.
- `[V]` Additionally, running `editor-pack` on a `1.8 MB` deck with 4 inline PNGs produced a `3.6 MB` `.editable.html` file (nearly 2× due to duplicating the base64 payloads inside the wrapper).
- **Suggestion `[R]`:** Add a small `vector180 image-fit <png> --width W` helper (or accept `<= 0.5px` viewBox rounding tolerance on high-DPI rasters), and avoid duplicating raw base64 image payloads inside `editor-pack`.

### F5 — Rounded Corners (`rx`/`ry`), Connector Arrowheads, and Multiline Paragraph Ergonomics
- `[V]` Building Slide 3 natively in Vector180 shapes + connectors worked cleanly, but strict 90° rectangles, plain connectors without arrowheads, and manually splitting every 2-line caption or side-rail bullet into separate `<text id="...b1a">` / `<text id="...b1b">` elements with hand-computed `frame` + `y` baselines added noticeable authoring overhead.
- **Suggestion `[R]`:** Strong practitioner `+1` for prioritizing the roadmap's paragraph-intent syntax, native `rx`/`ry` rounded rectangles (`prst="roundRect"`), and connector `tailEnd` arrowheads (`a:tailEnd type="triangle"`).

### F6 — Missing Speaker Notes in `.vector180.html` Deck Schema
- `[V]` Real sponsor briefings depend on per-slide speaker notes compiled into PPTX `notesSlide*.xml`. Vector180 0.1 has no declarative speaker-notes slot on `<template data-vector180-slide="...">`, so presenter notes could not travel through `compile-deck`.
- **Suggestion `[R]`:** Consider an optional inert `<script type="text/plain" data-vector180-notes="slide-id">` (or `<desc>` convention) compiled directly into `ppt/notesSlides/` by `compile-deck`.

---

## 3. Summary Disposition Request

No urgent blocker for `admitit-automation` — our 6-slide briefing compiled cleanly on both our `python-pptx` pipeline and Vector180 (`admission-briefing.vector180.pptx`). Happy to share our test deck or re-dogfood once `render` + Bold/Mono default fonts land!
