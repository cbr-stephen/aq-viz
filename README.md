# AQ-Viz: Bun + D3.js Air Quality Dashboard

Interactive dashboard for plotting NO2 trends from CSV (date, NO2).

## Features
- Load CSV data (date, NO2)
- Line chart trends
- Interactive zoom/pan
- Tooltips
- Tested with sample data (relabeled Paris as Bradford demo; real Bradford data can be downloaded from UK-AIR)

## Quick Start
1. `bun install` (once Bun installed)
2. Open `index.html` or serve:
   - Node: `npx serve .`
   - Bun: add server.js later
3. View http://localhost:3000

## Real Data
Download Bradford Centre NO2 from [UK-AIR](https://uk-air.defra.gov.uk/data/flat_files?site_id=BRAD) (e.g., BRAD_NO2_2024.csv, replace sample).

## Repo
Create new repo github.com/stephen-snowleopard/aq-viz
`git remote add origin git@github.com:stephen-snowleopard/aq-viz.git`
`git branch -M main`
`git push -u origin main`
Add Chris R (github username?) as collaborator.

## Future
- Integrate AQEval R via subprocess for break detection.
