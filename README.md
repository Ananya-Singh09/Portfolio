# Ananya Singh — Portfolio

My personal portfolio: a single static page with my journey, skills, projects, certificates and résumés.

**Live site:** https://ananya-singh09.github.io/Portfolio/

## What's inside

- **Hero** with a short intro and my photo
- **My journey** timeline (GLA University, hackathon, school)
- **My toolbox** with floating tech logos, grouped by area
- **Selected work** with screenshots of my live projects:
  - [Time Series Anomaly Detection Suite](https://time-series-anomaly-detection-suite.onrender.com)
  - [LeadOps](https://leadops-henna.vercel.app)
  - [India Weather & Air Quality Dashboard](https://india-weather-dashboard.onrender.com)
  - [India Air Quality Lakehouse](https://github.com/Ananya-Singh09/india-air-quality-lakehouse)
- **Certificates** and **contact**, with downloadable résumés for each role

## Tech

Plain HTML, CSS and a little JavaScript. No build step and no frameworks. Fonts come from Google Fonts. The tech logos come from [Simple Icons](https://simpleicons.org) (CC0).

## Project structure

```
index.html          the page
css/style.css       all styles (colours and fonts are at the top)
js/main.js          sticky nav, scroll fade-ins, footer year
assets/img/         photo and project screenshots
assets/logos/       tech logos for the toolbox
assets/resume/      résumé PDFs
.github/workflows/  deploys the site to GitHub Pages on every push to main
```

## Run it locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Deploy

Every push to `main` deploys to GitHub Pages through `.github/workflows/pages.yml`.
In the repo's **Settings → Pages**, set **Source** to **GitHub Actions** (one time only).

## Updating

- **Add a project:** copy one `<article class="project">` block in `index.html` and put the screenshot in `assets/img/projects/`.
- **Add a skill:** add an `<li>` to the right `<ul class="lane">` and the logo SVG to `assets/logos/`.
- **Change colours:** edit the variables at the top of `css/style.css`.
