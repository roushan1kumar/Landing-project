
# Landing Pages Project (Aster & BlueBell Universities)

This project contains two single-page landing pages (LP-1 and LP-2), simple API JSON files, and instructions to deploy.

## What is included
- LP-1: `LP-1/index.html`, `LP-1/styles.css`
- LP-2: `LP-2/index.html`, `LP-2/styles.css`
- API JSON files: `api/aster.json`, `api/blubell.json`, `api/fees-aster.json`, `api/fees-blubell.json`
- README (this file)

## How it works
- Each landing page loads its university data from a local `api/{uni}.json`.
- Clicking **Check Course-wise Fees** opens a modal that loads `fees-{uni}.json`.
- Lead form submits (AJAX) to a Pipedream endpoint. Replace the placeholder string in the HTML files:
  - `PD_ENDPOINT = "REPLACE_WITH_YOUR_PIPEDREAM_ENDPOINT"`

## Pipedream setup (quick)
1. Go to https://pipedream.com and create a new workflow with **HTTP / Webhook** trigger.
2. Copy the endpoint URL (looks like `https://abc.m.pipedream.net`) and paste into the two `index.html` files replacing placeholder.
3. Optionally, add steps in Pipedream to validate and save leads to Google Sheets, Airtable, or Slack.

## Deployment suggestions
- **Vercel** or **Netlify**: Create a new project, connect your GitHub repo (or deploy from local). Both provide free HTTPS.
- Place `api/` JSON files in the `public/` folder (Vercel/Netlify) or keep them alongside static files.

## Testing locally
Open `LP-1/index.html` and `LP-2/index.html` in a browser (Chrome recommended). For fetch to local `api/` files to work, run a simple local server:
```
# using Python 3
python3 -m http.server 8000
# then open http://localhost:8000/LP-1/
```

## Submission checklist
- Live landing page URLs (deploy to Vercel/Netlify)
- Drive link of project folder (you can upload the zip)
- Pipedream workflow link or exported JSON

## Notes
- Phone validation enforces 10 digits.
- No back-end beyond static JSONs included here; Pipedream handles lead ingestion.
