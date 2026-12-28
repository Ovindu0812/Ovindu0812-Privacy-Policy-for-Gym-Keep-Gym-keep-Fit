# Gym Keep

This repository contains the public website for Gym Keep, an app for gym owners and front-desk teams. The homepage introduces member management, membership plans, payments, check-ins, reports, and expenses. The site also hosts the privacy policy and account deletion guidance for Gym Keep and Gym Keep Fit.

## Run locally

With Node.js, npm, and Python 3 installed, run this command from the repository root.

```sh
npm run dev
```

Open [the homepage](http://127.0.0.1:5173/) or [the privacy policy](http://127.0.0.1:5173/privacy-policy/). Press `Ctrl+C` to stop the server.

The [account deletion guide](http://127.0.0.1:5173/delete-account/) explains the support email and in-app request paths.

If you have Python 3, you can also start the server directly.

```sh
python3 -m http.server 5173 --bind 127.0.0.1
```

## Project files

| File | Purpose |
| --- | --- |
| [`index.html`](index.html) | Homepage and product feature overview |
| [`privacy-policy/index.html`](privacy-policy/index.html) | Privacy policy page |
| [`delete-account/index.html`](delete-account/index.html) | Account deletion instructions for Gym Keep and Gym Keep Fit |
| [`styles.css`](styles.css) | Shared styles for both pages |
| [`assets/gym-keep-logo.png`](assets/gym-keep-logo.png) | Logo and favicon |

## Deploy

Publish `index.html`, `styles.css`, `assets/`, and `privacy-policy/` to the root of a static site host. Keep the directory structure intact, as the privacy policy uses links relative to the site root.
