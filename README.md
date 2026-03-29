# NextGen Power Solutions

A solar energy company website built in **3 distinct design variants**, each using React + Vite. All three share the same pages and content — only the visual theme differs.

---

## Project Structure

```
NextGenPowerSolutions/
├── design1/          # Black & Gold — Luxury dark theme
├── design2/          # Sky Blue & Sunlight — Clean, bright solar theme
├── design3/          # Aurora Glassmorphism — Dark space with neon green accents
├── image.png         # Company logo (used across all designs)
├── .gitignore
└── README.md
```

Each design folder is a standalone Vite + React app:

```
designX/
├── public/
│   └── logo.png          # Logo copied from root image.png
├── src/
│   ├── App.jsx           # All pages & components
│   ├── App.css           # Design-specific styles
│   ├── index.css         # Global styles & animations
│   └── main.jsx          # React entry point
├── index.html
├── package.json
└── vite.config.js
```

---

## Pages

All 3 designs include the same 4 pages (single-page app with client-side navigation):

| Page | Description |
|------|-------------|
| **Home** | Hero section, stats bar, 6 service cards, Why Us section, CTA banner |
| **About** | Mission/Vision/Values, company timeline (2009–2024), team, certifications |
| **FAQ** | 10 accordion-style solar FAQs with contact options |
| **Contact** | Enquiry form (name, phone, email, city, type, message) + office details |

---

## Prerequisites

Make sure you have the following installed:

- [Node.js](https://nodejs.org/) v18 or higher
- npm v9 or higher

Verify with:

```bash
node -v
npm -v
```

---

## Getting Started

### Run Design 1 — Black & Gold

```bash
cd design1
npm install
npm run dev
```

Opens at → http://localhost:5173

---

### Run Design 2 — Sky Blue & Sunlight

```bash
cd design2
npm install
npm run dev
```

Opens at → http://localhost:5174

---

### Run Design 3 — Aurora Glassmorphism

```bash
cd design3
npm install
npm run dev
```

Opens at → http://localhost:5175

> **Note:** If you run multiple designs simultaneously, Vite auto-assigns the next available port.

---

## Build for Production

To generate a production-ready build for any design:

```bash
cd design1   # or design2 / design3
npm run build
```

Output goes to `designX/dist/`. Preview the build locally:

```bash
npm run preview
```

---

## Design Themes

### Design 1 — Black & Gold
- Background: Deep black (`#0a0a0a`)
- Accents: Gold shimmer (`#c9a84c`)
- Typography: Playfair Display (serif) + Inter
- Style: Luxury agency, rotating gold rings, gold gradient text

### Design 2 — Sky Blue & Sunlight
- Background: White / sky blue gradient
- Accents: Orange (`#f97316`) + Yellow (`#fbbf24`) + Sky blue (`#0ea5e9`)
- Typography: Inter
- Style: Clean solar business, animated sun with rays, wave dividers

### Design 3 — Aurora Glassmorphism
- Background: Deep space (`#030712`)
- Accents: Green (`#22c55e`) + Cyan (`#06b6d4`) + Amber (`#f59e0b`)
- Typography: Space Grotesk + Space Mono
- Style: Dark glassmorphism, aurora orbs, floating particles, neon glow

---

## Tech Stack

- **React** 18
- **Vite** 5
- **Pure CSS** (no UI libraries)
- **Google Fonts** (loaded via CDN)

---

## Logo

The company logo (`image.png`) is copied into each design's `public/` folder as `logo.png` and referenced as `/logo.png` in the app. To update the logo, replace `image.png` at the root and re-copy:

```bash
cp image.png design1/public/logo.png
cp image.png design2/public/logo.png
cp image.png design3/public/logo.png
```

---

## Live Deployments

| Design | URL |
|--------|-----|
| Design 1 — Black & Gold | https://design1-beta-weld.vercel.app |
| Design 2 — Sky & Sunlight | https://design2-seven.vercel.app |
| Design 3 — Aurora Glass | https://design3-sigma.vercel.app |

---

## License

© 2026 NextGen Power Solutions. All rights reserved.
