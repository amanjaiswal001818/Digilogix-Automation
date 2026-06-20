# DIGILOGIX AUTOMATION — Immersive Facility Website

An interactive, scroll-driven 3D landing page. The visitor doesn't browse a
company — they travel through an operating industrial facility, from the
exterior, through the PLC / SCADA / power / turnkey bays, into the command room
where client systems are "running," and out to the signal (contact) terminal.

Built with **Three.js (r128)** + **GSAP ScrollTrigger**, in a single
self-contained `index.html`. No build step, no installation.

---

## 1. Run it

### Option A — just open it (simplest)
Double-click **`index.html`**. It opens in your browser and runs.

> Requires an internet connection on first load: Three.js, GSAP and the fonts
> are pulled from public CDNs. Everything else is inside the file.

### Option B — run a local server (recommended for testing logos)
Serving over `http://` (instead of `file://`) makes the `logos/` folder load
reliably in every browser. From inside this folder:

```bash
# Python 3 (already on most machines)
python -m http.server 8000
```

Then open <http://localhost:8000> in your browser.

(Node alternative: `npx serve` then open the printed URL.)

---

## 2. Add the client logos

The command-room tags already show each client as a styled text wordmark.
To swap in a real logo, drop an image into the **`logos/`** folder using the
exact filename below. The page loads it automatically and hides the text
fallback. If a file is missing, the text wordmark simply stays.

**Format:** `.svg` preferred (sharpest). `.png` also works — same name, `.png`
extension. Transparent background, roughly 200px+ wide.

| File to drop in `logos/`           | Client                      |
|------------------------------------|-----------------------------|
| `suzlon_energy.svg`                | Suzlon Energy               |
| `praxair_india.svg`                | Praxair India               |
| `l_t_knowledge_city.svg`           | L&T Knowledge City          |
| `rr_kabel.svg`                     | RR Kabel                    |
| `deepak_nitrite.svg`               | Deepak Nitrite              |
| `fosroc_chemicals.svg`             | Fosroc Chemicals            |
| `akshar_chemicals.svg`             | Akshar Chemicals            |
| `pharma_interchemie.svg`           | Pharma Interchemie          |
| `osaka_pharmaceuticals.svg`        | Osaka Pharmaceuticals       |
| `wintech_pharmaceuticals.svg`      | Wintech Pharmaceuticals     |
| `innotech_automation.svg`          | Innotech Automation         |
| `unique_airtech.svg`               | Unique Airtech              |
| `shashi_enterprise.svg`            | Shashi Enterprise           |
| `sugam_dairy_amul_group.svg`       | Sugam Dairy (AMUL Group)    |
| `simem_environment.svg`            | Simem Environment           |
| `vinayak_copper.svg`               | Vinayak Copper              |

> **IP reminder:** only use logos you have the right to display. Client brand
> marks belong to those companies — get written clearance before publishing.

The commissioning one-liners under each tag (e.g. "18 panels commissioned")
are **placeholders**. Replace them with real project figures in `index.html`
(search for the `BAYS` array near the top of the first `<script>` block).

---

## 3. Wire the contact form (EmailJS)

The "Commissioning terminal" currently simulates a transmit sequence. To send
real email, sign up at <https://www.emailjs.com>, add their SDK, and replace
the marked spot. In `index.html`, find:

```js
// production: wire EmailJS here, e.g. emailjs.send('service','template',{name,email,...})
```

and call `emailjs.send(...)` with your service/template IDs and the field values
(`f-name`, `f-org`, `f-email`, `f-msg`).

---

## 4. Brand / contact details — CONFIRM BEFORE LAUNCH

The design brief names **DIGILOGIX Automation Pvt. Ltd.**, while the supplied
company profile is branded **Viraj Electromac** (same 16 clients, same
capabilities). The site uses DIGILOGIX branding and pulls contact details from
the Viraj Electromac profile **as placeholders**.

Before going live, confirm which is the operating entity and update, in the
`<footer>` of `index.html`:
- registered name, factory address
- phone, email, website domain

---

## 5. Things you can tune quickly

All in `index.html`:

- **Colours** — the `:root` CSS variables at the top (`--navy`, `--orange`,
  `--sky`, `--white`).
- **Corridor feel** — in `buildCorridor()`: `halfW` (width), `ceilY` (height).
  Lower `halfW` = tighter tunnel; raise `ceilY` = taller hall.
- **Atmosphere** — `scene.fog` density (lower = see further down the corridor).
- **Dust amount** — the `N` value inside `buildDust()`.
- **Copy** — all headings/labels are plain HTML in the `<main>` sections.

---

## Folder structure

```
digilogix-site/
├── index.html        ← the whole site
├── README.md         ← this file
├── logos/            ← drop cleared client logos here (see section 2)
└── assets/
    └── digilogix_logo.jpeg   ← original brand mark, for reference
```

---

## Notes on the production stack

This single file is faithful, production-grade **vanilla Three.js**. Your
original brief targeted React Three Fiber + Spline + GLSL + post-processing
(bloom / depth of field) — a larger studio build. The logic here ports directly:
the camera-spine, packet, corridor and prop builders become R3F components, and
you'd add `@react-three/postprocessing` for true bloom + DoF and Spline for
higher-fidelity machinery. The "glow" here is achieved with additive sprite
geometry as a lightweight stand-in for that bloom pass.
