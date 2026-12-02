# KNX Travel Agency Website

Premium responsive static travel agency website made with HTML, CSS and vanilla JavaScript. It can be hosted directly on GitHub Pages; no build step, database or server is required.

## Features
- Editorial travel-inspired design with a secondary palette: sage, warm ivory, muted terracotta, dusty lavender and charcoal.
- Responsive desktop, tablet and mobile layouts.
- Mobile navigation and destination cards.
- Trip enquiry form: destination, departure date, travellers and trip style.
- WhatsApp enquiry handoff after configuring your business number.
- Newsletter front-end demo.

## Run locally
Open `index.html` in a browser, or run `python -m http.server 8000` in this folder and visit `http://localhost:8000`.

## Configure WhatsApp
Edit `config.js` and replace the placeholder with your WhatsApp Business number, including country code and digits only. Example Nigeria: `2348012345678`.

## Publish on GitHub Pages
1. Create a GitHub repository (for example `knx-travel-agency`).
2. Upload all files in this folder to the repository root.
3. Open **Settings → Pages**.
4. Under Build and deployment, select **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish your live URL.

## Before launch
- Replace KNX with your official agency name, logo and contact details.
- Update `config.js` with your WhatsApp number.
- Replace demo destinations and imagery with your real packages, availability and prices.
- Connect a newsletter service if you want to store subscriber emails. The included newsletter form is a UI demonstration only.
- The booking form sends an enquiry to WhatsApp. It does not process payments, issue tickets or confirm live travel inventory.

## Project structure
```
knx-travel-agency/
├── index.html
├── styles.css
├── config.js
├── script.js
└── README.md
```
