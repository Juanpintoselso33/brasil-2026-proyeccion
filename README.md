# Brazil 2026 presidential runoff — live projection

**Live dashboard:** https://juanpintoselso33.github.io/brasil-2026-proyeccion/?lang=en

![Dashboard](docs/screenshot.png)

Live projection of the second round of Brazil's 2026 presidential election (Flávio Bolsonaro vs. Lula), updated from the official count as it comes in. It was the first board of the series: the same model family was later extended to Spain and the US midterms.

## What it shows

- Projected final share for each candidate with confidence intervals, and the probability of winning
- Map by state and municipality (Leaflet), with what is counted and what is still pending
- How the projection evolved over the night (`history.json`)

## Structure

This repository is the published site: `index.html`, `lib/` (Leaflet, Chart.js), `geo/` (boundaries), and `data.json` / `history.json`, which the live model refreshes during the count.

**Stack:** JavaScript, Leaflet, Chart.js, HTML/CSS, GitHub Pages; model in Python.

Part of a series of live election projections: [Spain 2026](https://github.com/Juanpintoselso33/espana-2026-proyeccion) · [US midterms 2026](https://github.com/Juanpintoselso33/midterms-2026-proyeccion) · [Uruguay BPS 2026](https://github.com/Juanpintoselso33/bps-2026-proyeccion).
