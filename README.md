# DeepRouter — Landing Page

Temporary marketing landing page for [DeepRouter](https://github.com/deeprouter-ai),
built for the AWS grant application. Single static `index.html`, no build step.

> One API for every model, intelligently routed. Built on AWS.

**Live:** https://deeprouter.co (custom domain) · https://deeprouter-ai.github.io/landing/ (Pages default)

## Stack

- Single `index.html` — Tailwind via CDN + inline CSS, Plus Jakarta Sans (Google Fonts)
- Brand follows the DeepRouter design system (cream `#F7F4ED` / charcoal `#1C1C1C` / AI-blue `#2563FF`)
- Real brand logo in `assets/` (sourced from `deeprouter/docs/brand/`), `favicon.ico` at root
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

### Custom domain — `deeprouter.co` (GoDaddy)

The repo's `CNAME` file already pins the apex domain `deeprouter.co`. To finish, set
these DNS records in **GoDaddy → My Products → DNS** for `deeprouter.co`:

| Type | Name | Value | Notes |
|---|---|---|---|
| A | `@` | `185.199.108.153` | GitHub Pages |
| A | `@` | `185.199.109.153` | GitHub Pages |
| A | `@` | `185.199.110.153` | GitHub Pages |
| A | `@` | `185.199.111.153` | GitHub Pages |
| CNAME | `www` | `deeprouter-ai.github.io` | redirects www → apex |

Remove GoDaddy's default "Parked" / forwarding A record on `@` first, or it will
conflict. DNS propagation takes minutes to a couple of hours. After it resolves,
GitHub auto-provisions an HTTPS cert; enable **Enforce HTTPS** under Settings → Pages.

## TODO before going live

- [ ] Set the GoDaddy DNS records above and wait for propagation.
- [ ] Confirm the contact email (`hello@deeprouter.co`) is live (set up email forwarding on the domain).
- [ ] Swap the API base URL / example key (`api.deeprouter.co/v1`) if the public endpoint differs.
