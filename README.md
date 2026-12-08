# JBT Solution homepage

A lightweight, responsive static homepage for [jbtsolution.com](https://jbtsolution.com).

## Files

- `index.html` — page content and metadata
- `styles.css` — responsive layout and visual styling
- `script.js` — mobile navigation and current footer year

## Run locally

Open `index.html` in a browser, or start a local static server:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Deploy with GitHub Pages

1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the `main` branch and the `/ (root)` folder, then save.
4. Once GitHub Pages publishes the site, add `jbtsolution.com` as the custom domain in Pages settings.
5. Configure DNS at your domain registrar using the records GitHub Pages displays. Enable HTTPS after DNS is verified.

## Before launch

- Confirm the contact email in the contact button in `index.html` (currently `hello@jbtsolution.com`).
- Add any preferred company details, social links or portfolio examples.
- Configure domain DNS at your registrar; this repository does not change DNS automatically.

No build tools or dependencies are required.