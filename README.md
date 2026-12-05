# 2KㅤᎫISANㅤYT

Free Fire TCP Guild Bot & Rank System web application.

**Brand:** 2KㅤᎫISANㅤYT  
**Theme:** Black background + Red accents + White text  
**Features:** Guest account generator (JISAN prefix), live console, dashboard, admin panel.

## Configuration

Set environment variables: `API_SECRET_KEY`, `CLIENT_SECRET`, `ADMIN_PASSWORD`.

## Run

Install dependencies from `requirements.txt`, then use `Procfile`, `Dockerfile`, or `railway.json`.

Logo: `/assets/fire_jisan_logo.png` (YouTube channel avatar of FIRE JISAN 2.0)


## Render deployment

Use the included `render.yaml` with Render Blueprint deployment. It configures a paid Starter web service and a 1 GB persistent disk at `/var/data` so JSON data and team files survive restarts. Render generates `ADMIN_PASSWORD`; retrieve it from the service Environment settings. See `RENDER_DEPLOYMENT.md` for details and verification limits.
