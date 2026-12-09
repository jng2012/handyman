# ReVive Home SG website

A one-page static site for ReVive Home SG, a handyman services business. Plain HTML and CSS, with no build step or dependencies.

## Files

- `index.html`: page content
- `styles.css`: styling (colours are set at the top)
- `logo.png`: ReVive Home SG logo (also used as the site icon)
- `vercel.json`: Vercel settings

## Deploy on Vercel

1. In Vercel, choose **Add New > Project** and import this repository.
2. Set **Framework Preset** to **Other**. Leave the build command and output directory empty, and keep the root directory at the repository root.
3. Deploy.

## Preview locally

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Before going live

- Replace every `[bracketed]` placeholder in `index.html` (client quote, email, phone and city).
- Use a real client quote with the client's permission, or remove the testimonial section.
- Review the headline, supporting line and service descriptions, which are sample copy.
