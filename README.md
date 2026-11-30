# 🐾 SafePaw | From Street to Home

A multi-page **pet rescue & adoption website** built with pure **HTML, CSS and vanilla JavaScript** — no frameworks, no build tools. Designed as a course project for INT6110 *Creative Multimedia and Design* at The Education University of Hong Kong (2025), and deployed live via **GitHub Pages**.

> **Live site:** [https://s1165457-jpg.github.io/safepaw/](https://s1165457-jpg.github.io/safepaw/)

## What it does

SafePaw connects stray animals with people willing to help, built around four pillars:

- **Adopt** — browse adoptable friends and submit an adoption application
- **Donate** — "Make an Impact" page supporting rescue operations
- **Volunteer** — join the movement with a working application form
- **Learn** — science-based content on animal sentience and feeding

## Pages

| Page | Purpose |
|---|---|
| `index.html` | Landing page — "From Street to Home" hero, how we change lives, live impact statistics |
| `adopt.html` | Gallery of animals looking for a home |
| `apply-adopt.html` | Adoption application form |
| `donate.html` | Donation / support page |
| `volunteer.html` | Volunteer sign-up with form validation and confirmation feedback |
| `feed.html` | Scientific Feeding Encyclopedia |
| `emotion.html` | The Science of Animal Sentience, with an interactive mini-poll |
| `story.html` | Rescue Chronicles — real rescue stories |
| `about.html` | Mission and team |
| `login.html` / `register.html` | Account pages |

## Technical highlights

- **Zero dependencies** — hand-written HTML/CSS/JS, no frameworks or libraries
- **Responsive layout** — mobile-first `viewport` handling and flexible grids
- **Auto nav highlighting** — JavaScript detects the current page and marks the active link
- **Scroll animations** — `IntersectionObserver` triggers fade-in effects as sections enter the viewport (unobserved after firing for performance)
- **Form handling** — volunteer form validates input and returns a personalised confirmation message
- **Design system** — consistent palette driven by CSS custom properties (`--protein-red`, `--safe-green`, `--grain-yellow`, `--science-navy`), sticky navigation bar

## Project structure

```
.
├── index.html            # landing page
├── adopt.html / apply-adopt.html
├── donate.html
├── volunteer.html
├── feed.html / emotion.html / story.html
├── about.html
├── login.html / register.html
├── css/style.css         # global stylesheet
├── js/main.js            # nav highlight, scroll animations, form logic
└── images/               # site assets
```

## Run locally

No build step needed — just open `index.html` in a browser, or serve it:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deployment

Hosted on **GitHub Pages** from the `main` branch. Any push to `main` redeploys automatically.
