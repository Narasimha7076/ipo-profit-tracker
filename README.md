# My IPO Profit Tracker — Mobile PWA

## Run locally
Use a local web server (not `file://`), for example:

```bash
python -m http.server 8080
```

Then open:
http://localhost:8080

## Use on your phone
Deploy this folder to a static host such as GitHub Pages, Netlify, or Vercel.
Open the HTTPS URL on your phone and use the browser's **Add to Home Screen / Install app** option.

## Important
The app still obtains live IPO data directly from the InvestorGain endpoint used by the original project.
If that endpoint blocks browser cross-origin requests, a small backend/proxy will be needed. The app now caches the last successful dataset so the UI remains usable offline.
