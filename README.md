# Lumina Lunar Moon Phase & Live Sky Widgets

![Zero Trackers](https://img.shields.io/badge/Tracking-Zero_Cookies_%26_Ads-10b981?style=flat-square)
![Global Hubs](https://img.shields.io/badge/Dark_Sky_Hubs-276_Locations-38bdf8?style=flat-square)
![Themes](https://img.shields.io/badge/Themes-dark_%7C_glass_%7C_night_%7C_light-6366f1?style=flat-square)
![Release](https://img.shields.io/badge/Release-v1.0.0-0ea5e9?style=flat-square)

Two lightweight (`~11KB` gzipped), privacy-first astronomy widgets powered by deterministic lunar ephemeris, NASA LRO orthographic surface rendering, and live Open-Meteo cloud telemetry. Zero cookies, zero ad trackers, and automatic Northern/Southern Hemisphere sky tilt.

- **Interactive Builder (276 Cities & Dark-Sky Reserves):** https://luminalunar.com/widget/
- **Direct Iframe Endpoint (`/embed/`):** https://luminalunar.com/embed/
- **Full 3D Moon Visualizer:** https://luminalunar.com/

![Lumina Lunar Widget Live Preview](widget-preview.png)

---

## Widgets Included

1. **Live Astronomical Sky Report Widget (`sky-report`)** — Combines real-time Moon phase, lunar distance, rise/set ephemeris, and live Open-Meteo cloud cover, temperature, rain risk, and stargazing seeing verdict (`Clear Skies` / `Fair Seeing` / `Poor Seeing`) up to `620px` wide.
2. **Real-Time Moon Phase Widget (`standard`, `compact`, `horizontal`)** — Renders illumination percentage, synodic age, orbital distance, and accurate terminator shadow + hemisphere orientation (`dark`, `glass`, `night`, `light` themes).

---

## 1. Native HTML & JS Drop-In (Recommended)

### Live Astronomical Sky Report Card

```html
<div class="lumina-sky-report-widget"
     data-theme="dark"
     data-location="Auckland"
     data-slug="auckland"
     data-lat="-36.85"
     data-lon="174.76">
  <a href="https://luminalunar.com/stargazing/auckland/" target="_blank" rel="noopener">
    Auckland Stargazing &amp; Live Sky Report by Lumina Lunar
  </a>
</div>
<script src="https://luminalunar.com/assets/widget.js" async></script>
```

### Real-Time Moon Phase Card (Standard / Compact / Horizontal)

```html
<div class="lumina-moon-widget"
     data-theme="dark"
     data-layout="standard"
     data-hemisphere="south">
  <a href="https://luminalunar.com/" target="_blank" rel="noopener">
    Real-Time Moon Phase by Lumina Lunar
  </a>
</div>
<script src="https://luminalunar.com/assets/widget.js" async></script>
```

> Omit `data-hemisphere` and `data-lat`/`data-lon` for automatic client-side timezone hemisphere detection.

---

## 2. Notion, Obsidian & Self-Hosted Iframe Embeds

Paste directly into a Notion `/embed` block, Obsidian note, or self-hosted startpage (`Homepage`, `Homarr`, `Dashy`):

* **Moon Phase (Standard, Dark):**
  `https://luminalunar.com/embed/?theme=dark&layout=standard`
* **Moon Phase (Compact, Red Night-Vision):**
  `https://luminalunar.com/embed/?theme=night&layout=compact`
* **Moon Phase (Horizontal Strip, Transparent Glass):**
  `https://luminalunar.com/embed/?theme=glass&layout=horizontal`
* **Live Astronomical Sky Report (Full Weather + Ephemeris Card):**
  `https://luminalunar.com/embed/?layout=sky-report&theme=dark`

Pre-configure your city or certified International Dark Sky Reserve (`276` hubs available) at https://luminalunar.com/widget/.

---

## Attributes & URL Parameters

| Option | Values | Notes |
| --- | --- | --- |
| `theme` (`data-theme`) | `dark`, `glass`, `night`, `light` | `night` preserves dark-adapted red-light night vision |
| `layout` (`data-layout`) | `standard`, `compact`, `horizontal`, `sky-report` | `sky-report` includes live Open-Meteo cloud cover & temp |
| `hemisphere` (`data-hemisphere`) | `north`, `south` | Optional manual sky tilt override (auto-detected if omitted) |
| `lat` / `lon` (`data-lat` / `data-lon`) | `-90..90` / `-180..180` | Exact observer coordinates for rise/set & local weather |
| `loc` (`data-location`) | Text (up to 80 chars) | Display label and canonical dark-sky hub link matching |
| `slug` (`data-slug`) | Hub slug (optional) | Links footer directly to one of 276 verified hub pages |

---

## Quick Local Demo

Open [`examples/demo.html`](examples/demo.html) in any browser to preview all widget themes and layouts side by side.

---

## Features
- Crisp NASA LRO orthographic texture layered over an instant 0ms procedural lunar canvas
- Exact illumination %, synodic age, distance, and Northern/Southern Hemisphere terminator tilt
- Live Open-Meteo hourly cloud cover, temperature, precipitation probability, and seeing verdict in `sky-report`
- Strictly validated attributes, strict CSP framing headers on `/embed/`, zero cookies, and zero ad trackers

## Usage, Attribution & License
- **Code Snippets & Examples (`MIT`):** All integration HTML/CSS snippets in this repository and `examples/demo.html` are free to copy, adapt, and deploy on personal, educational, Notion/Obsidian, and commercial websites.
- **Hosted Widget Engine & Attribution (`luminalunar.com`):** The free hosted scripts and embed endpoints (`https://luminalunar.com/assets/widget.js`, `https://luminalunar.com/embed/`) include a compact footer credit linking back to `luminalunar.com`. Free usage requires keeping that attribution link visible and intact (do not strip the credit or mirror/re-host `widget.js` or `/embed/` assets elsewhere).

Live ephemeris, NASA lunar rendering, and dark-sky hub telemetry powered by [Lumina Lunar](https://luminalunar.com/).
