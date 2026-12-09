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

- Make sure the commitments (24-hour reply, 3-day workmanship guarantee) match what the business actually offers, and publish the guarantee's terms if there are any.
- To add testimonials later, use only real quotes with the customer's permission.
- Review the headline, supporting line and service descriptions, which are sample copy.
