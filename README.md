# Rand Oraij — Professional Portfolio

Personal portfolio of Rand Oraij, Full-Stack Developer (Web & Mobile). A static React single-page site with projects, experience, education, skills and a working contact form.

**Live:** https://r1356-w.github.io/Rand-Portfolio/

## Tech Stack

| Technology | Purpose |
|---|---|
| React 18 (Create React App) | UI |
| Tailwind CSS | Styling |
| Framer Motion | Animations |
| EmailJS | Contact form (client-side, no backend) |
| GitHub Pages | Hosting |

## Quick Start

```bash
npm install
npm start          # http://localhost:3002
```

## Contact Form Setup

The contact form sends mail through [EmailJS](https://www.emailjs.com/), so the site needs no server. Create a `.env` file in the project root (it is git-ignored):

```
REACT_APP_EMAILJS_SERVICE_ID=your_service_id
REACT_APP_EMAILJS_TEMPLATE_ID=your_template_id
REACT_APP_EMAILJS_PUBLIC_KEY=your_public_key
```

The template receives `name`, `email` and `message`. These values are baked into the build at build time, so set them before running `npm run build` / `npm run deploy`. The EmailJS public key is meant to be public; restrict allowed origins in the EmailJS dashboard.

## Project Structure

```
public/
├── index.html            # SEO / Open Graph tags + static fallback content
├── Rand_Oraij_CV.pdf     # Downloadable CV
└── images/               # Profile photo, social preview image
src/
├── components/
│   ├── Hero/             # Intro, profile photo, stats
│   ├── Projects/         # Mobile and web project cards
│   ├── Experience/       # Work timeline
│   ├── Education/
│   ├── Skills/
│   ├── Activities/
│   ├── Contact/          # Contact links + EmailJS form
│   └── UI/               # Navbar, Footer, shared pieces
├── App.js
└── index.css
```

## Deploy

```bash
npm run deploy     # builds and publishes build/ to the gh-pages branch
```

## Design

| Token | Hex | Usage |
|---|---|---|
| Background | `#0F172A` | Deep navy |
| Accent | `#22D3EE` | Cyan highlights |
| Glow | `#A855F7` | Purple accents |
| Sub-text | `#94A3B8` | Secondary text |

Fonts: Clash Display (headings), Satoshi (body), JetBrains Mono (tags).

---

Built by Rand Oraij · [GitHub](https://github.com/r1356-w)
