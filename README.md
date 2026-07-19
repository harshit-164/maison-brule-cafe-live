# CaffeineZone — Cafe Website

A content-rich, single-page cafe website built with the
[UI/UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) methodology
(v2.11). Rebuilt pass: rebranded to **CaffeineZone**, strict **3-color system**
(white / black / brown), and wired in the client's own 9 photos + 2 videos.

> **Stack:** plain `index.html` + Tailwind CSS (CDN) + Google Fonts + GSAP/ScrollTrigger.
> No build step → deploys straight to GitHub Pages.

---

## Design decisions (UI/UX Pro Max applied)

### 1. `ui-ux-pro-max` — data-driven system
Ran the repo's engine for "cafe coffee shop restaurant food warm hospitality". It returned a
Hero-Centric + Conversion pattern, Playfair Display SC + Karla typography, and a warm
appetizing palette. We then **constrained to the client's 3-color brief** (white/black/brown)
while keeping the engine's structure, contrast, and motion rules.

### 2. `design-system` — three-layer tokens, strict palette
Primitive → semantic → component tokens in `:root`. Only **three hues**:
- White `#FFFFFF` (backgrounds, light mode)
- Black `#0A0A0A` (text, footer, dark-mode base)
- Brown `#6F4E37` (+ darker `#4A3424`, lighter `#B08968` for dark-mode contrast)

Components reference `var(--…)` — never raw hex. Dark mode is a clean 3-hue inversion.

### 3. `ui-styling` — Tailwind + a11y + dark mode
Mobile-first breakpoints (375/768/1024/1440), real dark mode with `localStorage` memory,
visible `:focus-visible` rings, 44px+ tap targets, `prefers-reduced-motion` (videos hidden,
reveals static).

### 4. `brand` — CaffeineZone identity
Voice ("We don't do fast. We do good."), 3-color system, founder story. See `docs/brand-guidelines.md`.

### 5. `design` — custom SVG logo + icons (zero emoji-as-icons)
Coffee-cup SVG mark + Lucide-style stroke icons throughout.

### 6. `banner-design` — hero video block + brown CTA banner
Hero uses the client's `video-01.mp4` as a muted autoplay background (poster = photo-07).
CTA banner is a solid brown block. Story section uses `video-02.mp4`.

---

## Client assets used
- `assets/images/photo-01..09.jpg` — hero card, gallery (9 images)
- `assets/videos/video-01.mp4` — hero background loop
- `assets/videos/video-02.mp4` — story/roastery loop
All images `loading="lazy"` + `width/height` set (CLS = 0). Videos `muted loop playsinline`,
poster fallback, and hidden under `prefers-reduced-motion`.

## Sections
Hero (video) · Brand strip · Menu · CTA banner · Story (video) · Gallery · Team ·
Testimonials · Reservation (inline validation) · FAQ · Contact/Footer.

## Accessibility & quality checklist
- [x] No emoji as icons (SVG only)
- [x] `cursor: pointer` on all clickable elements
- [x] Hover transitions 150–300ms
- [x] Contrast ≥ 4.5:1 (light + dark)
- [x] Visible focus states
- [x] `prefers-reduced-motion` respected
- [x] Responsive 375/768/1024/1440 · no horizontal scroll
- [x] Lazy-loaded media + reserved space (CLS < 0.1)

## Run locally
```bash
python -m http.server 8000   # visit http://localhost:8000
```

*Note: assets are referenced by relative path `assets/...`, so the site must be served from
this folder (or deployed to Pages), not opened via `file://` for the videos to load.*

---
*Built by Bella using the UI/UX Pro Max methodology.*
