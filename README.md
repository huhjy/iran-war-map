# Operation Epic Fury — Conflict Map

An interactive map and timeline tracking the 2026 Iran war (Operation Epic Fury), built for non-experts.

## Features

- **Interactive map** with zoomable vector tiles, country borders, city labels
- **Scrollable timeline** of key events synced to the map
- **Strike visualization** — animated arcs trace attack trajectories between origin and target
- **Term explainer** — click any highlighted military/political term for a plain-English explanation
- **Analysis** — each event includes strategic context explaining what it means
- **Sources** — all events cite specific publications and reports

## Deploy

This is a static site. Deploy to Vercel:

```bash
npx vercel --prod
```

Or drag the `public/index.html` file to [Netlify Drop](https://app.netlify.com/drop).

## Data Sources

- CENTCOM press releases
- Wikipedia timelines
- ACLED Middle East Special Issue
- Critical Threats / ISW daily updates
- Al Jazeera, AP, Reuters, NYT, Stars and Stripes
- UK House of Commons Library briefings
- Britannica

## Tech

- [MapLibre GL JS](https://maplibre.org/) with [OpenFreeMap](https://openfreemap.org/) tiles
- Vanilla HTML/CSS/JS — single file, no build step
- Claude API for dynamic term explanations (optional, falls back to built-in glossary)
