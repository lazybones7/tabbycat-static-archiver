# Tabbycat Static Archiver

Strips everything public on a Tabbycat tournament site into flat static
HTML/CSS/JS and zips it for download. No login, no environment
variables required, since all the data it touches is public.

## Inputs

- **Tournament base URL**, e.g. `https://razm24.calicotab.com`, with or
  without a trailing slash.
- **Slug**, the tournament's slug exactly as in the URL, case
  sensitive.
- **Number of rounds**, defaults to 20. The archiver just tries rounds
  1 through this number and skips any that 404 (most tournaments don't
  have anywhere near 20 rounds, outrounds included). Raise it only if a
  tournament genuinely has more than 20 rounds.
- **Slow mode** (optional), for tournament sites on small or free-tier
  hosting that time out when hit quickly. Waits 2s between requests,
  allows longer timeouts (90s per page, 3 min for rendered pages), and
  retries failed pages up to 3 times with increasing waits. Adds roughly
  10-20 minutes for a typical tournament.

- **Include public API data** (recommended, off by default). When ticked, also saves the
  tournament's public Tabbycat API (`/api/v1/tournaments/<slug>/...`:
  tournament details, motions, rounds, pairings, teams, speakers,
  institutions, standings, and anything else public) as static JSON, so
  tools that read the API rather than the pages, such as DebateData,
  can still read the archive. Endpoints the tournament keeps private
  are skipped. Only works if the API is turned on for the original
  site.
- **Archive address** (optional, only used with API data), e.g. `https://nluo-intras.vercel.app`.
  The API's JSON links to itself with full addresses; these are
  rewritten to this address so they point at the archive instead of
  the original site. If left blank, they become `/api/...` with no
  domain, which some tools can't follow.

## Running locally

```bash
pip install -r requirements.txt
playwright install chromium
streamlit run app.py
```

## Deploying on Render

1. Push this folder to a GitHub repo.

2. Click **Deploy to Render**

   [![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy)
2. Render should detect the `Dockerfile` and offer Docker as the runtime.
3. Known concurrency limit: on Render's Starter plan (512MB RAM), plan
   for one archiving job at a time. Each job launches its own Chromium
   instance, so two people archiving at once risks an out-of-memory
   crash that kills the whole service for everyone using it.
