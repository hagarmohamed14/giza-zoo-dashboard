# Giza Zoo Operations Center — Vercel deploy

Static site: `index.html` (single file, all images embedded) + `vercel.json`.

## Deploy
1. Vercel dashboard -> Add New -> Project -> drag this folder (or import a Git repo containing these files).
   Or CLI: `npm i -g vercel && vercel --prod` inside this folder.
2. Framework preset: **Other**. No build command, output directory: `.`

## Notes
- Live OpenStreetMap roads/routing load in the visitor's browser (Overpass API) over HTTPS — works on Vercel.
  If OpenStreetMap cannot be reached, Smart Zoo Navigation falls back to the 3D photo twin (illustrative routes, clearly labelled).
- three.js is loaded from cdnjs.cloudflare.com (internet needed).
- All operational numbers (visitors, energy, CCTV, menus) are simulated and labelled as such.
