# Personal IT Portfolio – Anthony James V. Siarot

A responsive, single-page portfolio built with plain HTML, CSS, and JavaScript. No build step, no dependencies, no API keys.

**Live site:** https://astamlll5q-lab.github.io/portfolio/  <!-- TODO -->

## Sections
- Hero: name, target role, bio, GitHub / LinkedIn / resume links
- Projects: problem, tech stack, my role, live demo and source links
- Technical Skills: grouped by Languages, Frameworks, Databases, Tools
- Experience & Credentials
- Contact

## Features
- Mobile-first, responsive layout (CSS grid and flexbox)
- Accessible navigation: skip link, semantic landmarks, keyboard focus styles, ARIA on the menu button
- Automatic light/dark mode via `prefers-color-scheme`

## Project structure
```
.
├── index.html   # all markup, styles, and scripts
├── README.md
└── resume/
    └── resume.pdf
```

## Run locally
Open `index.html` in a browser, or run `python -m http.server` and visit `http://localhost:8000`.

## Deploy (GitHub Pages)
Repo → Settings → Pages → Source: `main` branch, `/ (root)` → Save.

## Notes
Layout was scaffolded with AI assistance; the project descriptions and case studies are my own work, as required by the course's academic integrity policy.
