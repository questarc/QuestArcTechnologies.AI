# QuestArc Technologies: Agentic AI Website

A static marketing site for **QuestArc Technologies** (Agentic AI software development for Healthtech, Fintech, Wealthtech, Education and Real Estate). It has no build step and no dependencies: plain HTML, CSS and JS, deployed free on **GitHub Pages**.

## Structure

```
index.html              Single-page site (hero, services, industries, PropTech, architecture, labs, FAQ, contact)
404.html                Custom not-found page
assets/css/styles.css   Navy AI theme, responsive, reduced-motion aware
assets/js/main.js       Neural-network canvas, nav, tabs, counters, scroll reveal, contact form
assets/img/             SVG illustrations, logo, OG share image and app icons
favicon.svg, site.webmanifest, robots.txt, sitemap.xml
.github/workflows/deploy.yml   Auto-deploys to GitHub Pages on every push to main
```

## Run locally

```bash
python -m http.server 8000
# open http://localhost:8000
```

## Deploy to GitHub Pages (free)

1. Create an empty **public** repository on GitHub, e.g. `questarc-website` (do not add a README).
2. Push this folder:
   ```bash
   git remote add origin https://github.com/<your-username>/questarc-website.git
   git push -u origin main
   ```
3. In the repo, go to **Settings → Pages → Build and deployment → Source** and choose **GitHub Actions**.
4. The **Deploy to GitHub Pages** workflow runs automatically. Your site goes live at
   `https://<your-username>.github.io/questarc-website/`.

### Custom domain (optional: www.questarctechnologies.com)

1. Create a file named `CNAME` in the repo root containing `www.questarctechnologies.com`.
2. At your DNS provider, add a `CNAME` record: `www` → `<your-username>.github.io`.
   For the apex domain, add `A` records to `185.199.108.153`, `185.199.109.153`, `185.199.110.153` and `185.199.111.153`.
3. In **Settings → Pages**, enter the custom domain and tick **Enforce HTTPS**.

The canonical URL, Open Graph tags, `robots.txt` and `sitemap.xml` already point to `https://www.questarctechnologies.com/`. If you stay on the `github.io` URL, update them.

## Contact form

GitHub Pages is static hosting, so the form validates its input and then opens the visitor's email client, addressed to `sales@questarctechnologies.com`. To collect submissions without email, point the form at a service such as Formspree or Web3Forms.

## Editing

- Colours: the CSS variables at the top of `assets/css/styles.css`.
- Rotating hero phrases: the `words` array in `assets/js/main.js`.
- Products and demos: the **AI Labs** section in `index.html`.
