# RecurLedger

[Open RecurLedger](https://brajesh31-dev.github.io/recurledger/) · [Repository](https://github.com/brajesh31-dev/recurledger) · [Brajesh Kumar](https://github.com/brajesh31-dev)

Track USD subscriptions in Egyptian pounds, filter by tag, chart spending and forecast renewals. The app tries jsDelivr and then UNPKG for exchange rates and keeps the last saved rate for offline use.

Subscriptions stay in browser storage. Export a JSON backup before moving to another browser or site and import it there. Install the app from a supported browser for offline access after the first successful load.

## Local development

Run `python -m http.server 8000` in the repository and open http://localhost:8000/. No build step is required.

## GitHub Pages

Pushes to `main` publish the repository root through [.github/workflows/pages.yml](.github/workflows/pages.yml). Select GitHub Actions as the Pages source. Keep local URLs relative so the manifest and service worker share the project scope at `/recurledger/`. Bump the shell cache version in `sw.js` when changing the offline file list.
