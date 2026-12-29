<div align="center">

# Neon Edge

**An animation-rich, scroll-driven agency landing page.**

A personal recreation of [OCHI](https://ochi.design)'s award-winning presentation-agency website, built with React, GSAP, Framer Motion and Locomotive Scroll as a deep dive into modern web motion.

[![Live Demo](https://img.shields.io/badge/Live_Demo-neon--edge.vercel.app-000000?style=for-the-badge&logo=vercel)](https://neon-edge.vercel.app)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev)
[![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)](https://vite.dev)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![GSAP](https://img.shields.io/badge/GSAP-3.12-88CE02?logo=greensock&logoColor=white)](https://gsap.com)
[![Framer Motion](https://img.shields.io/badge/Framer_Motion-12-000000?logo=framer&logoColor=white)](https://motion.dev)

[Live Demo](https://neon-edge.vercel.app) · [Report an issue](https://github.com/roshhanr/Neon-Edge/issues)

![Neon Edge preview](docs/preview.png)

</div>

## About

Neon Edge is a responsive, animation-first landing page that recreates the feel of a premium agency site:

- Bold oversized typography with an animated eye graphic in the hero section
- Smooth scrolling and parallax sections powered by Locomotive Scroll
- Scroll-triggered GSAP timelines and marquee text
- Interactive featured-work cards with hover previews
- Bright lime “About” section and animated footer

> **Attribution:** The design and copy are inspired by [OCHI](https://ochi.design), an award-winning presentation design agency. This is a non-commercial learning project; the original concept and visual assets belong to their respective owners. Branding (the “Neon Edge” name) and the implementation are my own.

## Tech stack

| Layer | Technology |
| --- | --- |
| UI | React 19, Vite 6 |
| Styling | Tailwind CSS 4 (`@tailwindcss/vite`) |
| Animation | GSAP 3, Framer Motion 12, Locomotive Scroll 5 |
| Icons | React Icons |

## Getting started

```bash
git clone https://github.com/roshhanr/Neon-Edge.git
cd Neon-Edge
npm install
npm run dev       # start the Vite dev server
npm run build     # production build into dist/
npm run preview   # preview the production build
npm run lint      # run ESLint
```

No environment variables are required. Some images are loaded from external URLs, so an internet connection is needed for the full visual experience.

## Project structure

```text
src/
├── assets/             # Local logos and favicon
├── components/
│   ├── Navbar.jsx      # Sticky navigation with mobile menu
│   ├── LandingPage.jsx # Hero section
│   ├── Marquee.jsx     # Animated marquee strip
│   ├── About.jsx       # Lime “About” section
│   ├── Eyes.jsx        # Eye graphic section
│   ├── Featured.jsx    # Featured work cards with hover previews
│   ├── Cards.jsx       # Client logo cards
│   └── Footer.jsx      # Footer with links and CTA
├── App.jsx             # Page composition and Locomotive Scroll setup
├── index.css           # Tailwind entry + global styles
└── main.jsx            # React entry point
```

## Notes

- The project was built as a frontend/animation practice piece and is not a production template.
- Links in the navbar are placeholders (`#`) and the “Start the project” button is a static CTA.
- The site is deployed on Vercel: [neon-edge.vercel.app](https://neon-edge.vercel.app).

## Credits

- Original design and content: [OCHI](https://ochi.design)
- Built by [Roshan R](https://github.com/roshhanr)
