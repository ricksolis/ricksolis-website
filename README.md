# ricksolis.com

Personal site: landing page + interactive P&L visualization demo.

- `/` — landing page ([index.html](index.html))
- `/pnl/` — P&L Visualization Tool (self-contained HTML export)

Hosted as a **static site on DigitalOcean App Platform** (free tier),
deployed automatically from this repo's `main` branch.

## Updating the site

Edit `index.html` (landing page) or replace `pnl/index.html` (new
visualization export), then:

```bash
git add -A && git commit -m "Update site" && git push
```

App Platform redeploys automatically on push.

## Alternative: Docker + Flask on a droplet

A Dockerized Flask version lives in [flask-docker/](flask-docker/) if this
ever needs server-side features. Before building it, copy the visualization
in: `cp pnl/index.html flask-docker/viztool/index.html`.
