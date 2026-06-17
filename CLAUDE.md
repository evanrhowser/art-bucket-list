# Art Bucket List

Static single-page web app for a couple to log artworks seen and maintain a bucket list.

## Stack

- Plain HTML/CSS/JS in a single `index.html` — no framework, no build step
- Leaflet loaded from CDN for the map
- Wikidata SPARQL for artwork lookup
- Data persists via `localStorage`
- Deploy: static GitHub Pages from `main` branch — `git push` auto-deploys

## Rules

- Never add frameworks, bundlers, or npm packages
- Make small surgical edits; never rewrite the whole file
- Preserve the existing museum wall-label visual style and CSS variables
- Profiles are shared between both people; favourites and notes are per person
