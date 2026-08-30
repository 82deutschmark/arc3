# arc3.sonpham.net — ARC-AGI-3 Duck Harness run logs

Static log-review site for our ARC-AGI-3 duck-harness experiments: pick a run, pick a
game, scrub board states, and read the agent's full per-turn decision traces.
Finished runs only — no live streaming.

Data and harness live in [sonpham-org/arc-3](https://github.com/sonpham-org/arc-3).
Served by Caddy on Railway.

## Favicon

Every page's tab icon is one of the 25 official ARC-AGI-3 games, picked at random per
load by `static/js/favicon.js`, reusing the 64x64 board thumbnails already shipped in
`static/img/games/`. The `<link rel="icon">` in each page's head is a static fallback
for when JavaScript is off. If the official set in `static/games/manifest.json` changes,
regenerate the id list at the top of `favicon.js` with the one-liner in its comment.
