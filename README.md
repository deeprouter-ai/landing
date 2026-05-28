# DeepRouter — Landing Page

Temporary marketing landing page for [DeepRouter](https://github.com/deeprouter-ai),
built for the AWS grant application. Single static `index.html`, no build step.

> One API for every model, intelligently routed. Built on AWS.

## Stack

- Single `index.html` — Tailwind via CDN + inline CSS, Plus Jakarta Sans (Google Fonts)
- Brand follows the DeepRouter design system (cream `#F7F4ED` / charcoal `#1C1C1C` / AI-blue `#2563FF`)
- Zero dependencies, zero build — just open the file

## Local preview

```bash
python3 -m http.server 8080   # then open http://localhost:8080
```

## Deploy (GitHub Pages)

Pages is configured to **deploy from the `main` branch root** — every push to
`main` republishes the site. No build step, no Actions workflow.

The site publishes at `https://deeprouter-ai.github.io/landing/`.

To change the source: **Settings → Pages → Build and deployment → Source:
Deploy from a branch → `main` / `(root)`**.

### Custom domain (optional)

To serve at `deeprouter.ai`, add a `CNAME` file containing the domain and set the
DNS records per GitHub's custom-domain docs, then set the domain under Settings → Pages.

## TODO before going live

- [ ] Drop in the real PNG logo (`logo.png` / `favicon`) — the current mark is a placeholder per the design system's "don't recreate the logo as SVG" rule.
- [ ] Confirm the contact email (`hello@deeprouter.ai`) is live.
- [ ] Swap the API base URL / example key if the public endpoint differs.
