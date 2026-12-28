<div align="center">
  <img src="./public/araxyslogo.png" alt="Araxys logo" width="110" />
  <h1>Araxys Docs</h1>
  <p><strong>Official documentation site for <a href="https://github.com/Samuel-Urrego/Araxys">Araxys</a> — plug &amp; play security for FastAPI.</strong></p>
  <p>25 static pages · 21 module guides · dark-first · instant Pagefind search · built with Astro 6 and Tailwind CSS v4</p>

  [![Astro](https://img.shields.io/badge/astro-6.3-%23BC52EE?style=flat-square&logo=astro&logoColor=white)](https://astro.build)
  [![Tailwind CSS](https://img.shields.io/badge/tailwindcss-4-%2338B2AC?style=flat-square&logo=tailwind-css&logoColor=white)](https://tailwindcss.com)
  [![Pagefind](https://img.shields.io/badge/pagefind-1.5-%23FF6B6B?style=flat-square)](https://pagefind.app)
  [![Vercel](https://img.shields.io/badge/vercel-static-%23000000?style=flat-square&logo=vercel&logoColor=white)](https://vercel.com)
  [![pnpm](https://img.shields.io/badge/pnpm-%234a4a4a?style=flat-square&logo=pnpm&logoColor=f69220)](https://pnpm.io)
  [![License](https://img.shields.io/badge/license-MIT-22c55e?style=flat-square)](./LICENSE)
</div>

https://github.com/user-attachments/assets/a7b8765c-4ef6-43ad-88f5-8b136531526a

<p align="center">
  <sub><strong>Araxys Docs in 11 seconds</strong> · <a href="./public/media/araxysweb-overview.mp4">backup MP4</a> · <a href="./public/media/araxysweb-overview.png">poster</a> · <a href="./docs/media-src/overview/">HyperFrames recipe</a> · silent, 1280×720</sub>
</p>

---

## What is this?

Araxys-Web is the documentation site for **Araxys v0.14.0**. It turns the library's guides into a
fast static reference: an introduction, **21 module guides**, a complete configuration
reference, CLI usage and a "What's New" changelog — **25 pages in total**, written as `.astro`
files and shipped as pre-rendered HTML with a client-side search index.

| | |
|---|---|
| **Framework** | Astro `^6.3.3` (`output: 'static'`, `@astrojs/vercel` adapter) |
| **Styling** | Tailwind CSS v4 via `@tailwindcss/vite` |
| **Search** | Pagefind `^1.5.2`, indexed after build into `.vercel/output/static` |
| **UI** | Dark-first design, Geist typeface, Material Symbols icons, 44px touch targets |
| **Deploy** | Static output on Vercel with Web Analytics enabled |
| **Package manager** | pnpm (Node.js 22.12+ required by Astro 6) |

---

## Architecture

<p align="center">
  <img src="./public/araxysweb-overview.svg" alt="Araxys-Web build flow: Astro source pages and DocsLayout are built with astro build, indexed by Pagefind, and served as static files from Vercel" width="100%">
</p>

```text
src/pages/*.astro ──▶ astro build ──▶ .vercel/output/static ──▶ pagefind --site … ──▶ Vercel static CDN ──▶ browser
        ▲                    ▲
  DocsLayout.astro      Tailwind v4 + public/ assets (logos, diagram, media)
```

`pnpm build` runs `astro build && pagefind --site .vercel/output/static`, so the search index
always matches the HTML that is deployed. There is no server runtime and no database.

---

## Pages

| Group | Pages |
|---|---|
| **Start here** | [Introduction](./src/pages/index.astro) |
| **Module guides (21)** | [API keys](./src/pages/api-keys.astro) · [Audit logging](./src/pages/audit-logging.astro) · [Brute force protection](./src/pages/brute-force-protection.astro) · [CORS policy](./src/pages/cors-policy.astro) · [CSRF protection](./src/pages/csrf-protection.astro) · [Honeypot](./src/pages/honeypot.astro) · [IP access control](./src/pages/ip-access-control.astro) · [JWT auth](./src/pages/jwt-auth.astro) · [Malware scanning](./src/pages/malware-scanning.astro) · [OIDC discovery](./src/pages/oidc-discovery.astro) · [OpenTelemetry](./src/pages/opentelemetry.astro) · [Prometheus metrics](./src/pages/prometheus-metrics.astro) · [Prompt injection](./src/pages/prompt-injection.astro) · [Rate limiting](./src/pages/rate-limiting.astro) · [Redis Sentinel & Cluster](./src/pages/redis-sentinel-cluster.astro) · [Sanitization](./src/pages/sanitization.astro) · [Secure headers](./src/pages/secure-headers.astro) · [Security webhooks](./src/pages/security-webhooks.astro) · [Session management](./src/pages/session-management.astro) · [WebAuthn / passkeys](./src/pages/webauthn-passkeys.astro) · [XXE protection](./src/pages/xxe-protection.astro) |
| **Reference** | [Configuration](./src/pages/configuration.astro) · [CLI](./src/pages/cli.astro) |
| **Changelog** | [What's New](./src/pages/whats-new.astro) |

> **Scope note:** the v0.14.0 additions — AWS WAF Bridge, Threat Intelligence Feeds, GraphQL
> Security, Security Headers Audit and Dynamic Secrets Rotation — are currently documented on
> the [What's New](./src/pages/whats-new.astro) and [Configuration](./src/pages/configuration.astro)
> pages rather than in dedicated guides. The library README and `docs/` cover them module by
> module.

---

## Local development

```bash
# Install dependencies
pnpm install

# Start the dev server (astro dev)
pnpm dev

# Production build + static search index
pnpm build

# Preview the production build
pnpm preview
```

`pnpm build` writes the static output to `.vercel/output/static` and then runs Pagefind
against that directory — if search returns nothing locally, the Pagefind step did not run.

### Project layout

```text
├── public/
│   ├── araxyslogo.png / araxyslogo-nobg.png / favicon-32x32.png
│   ├── araxysweb-overview.svg        # architecture diagram used in this README
│   └── media/
│       ├── araxysweb-overview.mp4    # 11.2 s site tour (1280×720, H.264, silent)
│       └── araxysweb-overview.png    # poster frame
├── src/
│   ├── layouts/DocsLayout.astro      # shared sidebar, search, theme, metadata
│   ├── pages/*.astro                 # 25 documentation pages
│   └── styles/global.css             # Tailwind v4 + design tokens
├── docs/media-src/overview/          # HyperFrames recipe for the tour video
├── astro.config.mjs                  # static output + Vercel adapter
└── package.json
```

### Editing content

1. Add or edit a page in `src/pages/<slug>.astro`. Pages use `DocsLayout` with a `title`,
   `description` and `activeNav` prop so the sidebar highlights the right entry.
2. Register the page in the navigation inside `src/layouts/DocsLayout.astro`.
3. Run `pnpm build` and confirm the new route and its search entries exist in the output.

### Regenerating the tour video

The MP4 and poster (11.2 s, 1280×720, H.264, silent, ~4.7 MB) are rendered from the HTML
recipe in `docs/media-src/overview/` (HyperFrames + local GSAP + bundled Geist/Inter/JetBrains
Mono fonts + FFmpeg). The middle section shows real captures of this site, stored in
`docs/media-src/overview/assets/site-*.png`.

```bash
# 1. Build the site and serve the static output
pnpm build
python -m http.server 8791 --bind 127.0.0.1 --directory .vercel/output/static &

# 2. Capture the three pages used in the video (1440x900 viewport, headless Chrome).
#    CHROME points at any chrome-headless-shell / Chrome binary.
CHROME="/path/to/chrome-headless-shell"
A=docs/media-src/overview/assets
shot() { "$CHROME" --headless --disable-gpu --hide-scrollbars --force-device-scale-factor=1 \
  --window-size=1440,900 --virtual-time-budget=4000 --screenshot="$A/$1" "http://127.0.0.1:8791/$2"; }
shot site-introduction.png ""
shot site-audit-logging.png "audit-logging/"
shot site-whats-new.png "whats-new/"

# 3. Lint and render the composition
cd docs/media-src/overview
npx hyperframes lint .
npx hyperframes render . -o ../../../public/media/araxysweb-overview.mp4 --fps 30 -q high

# 4. Extract the poster frame (hero, t = 2.0 s)
ffmpeg -y -ss 2.0 -i ../../../public/media/araxysweb-overview.mp4 -frames:v 1 -update 1 ../../../public/media/araxysweb-overview.png
```

---

## Version history

| Tag | Modules added |
|---|---|
| `v0.14.0` | AWS WAF Bridge, Threat Intelligence Feeds, GraphQL Security, Security Headers Audit, Dynamic Secrets Rotation |
| `v0.13.0` | XXE Protection, OIDC Discovery, Account Enumeration Prevention, automatic CSRF middleware |
| `v0.12.0` | Malware scanning |
| `v0.11.0` | Prompt injection detection |
| `v0.10.0` | WebAuthn / passkeys, Redis Sentinel & Cluster, webhook DLQ |

The library itself — source, tests and the full module/configuration reference — lives at
[**Samuel-Urrego/Araxys**](https://github.com/Samuel-Urrego/Araxys).

---

## License

MIT — see [LICENSE](./LICENSE).

## Author

Built by **Samuel Esteban Urrego Valencia**
· [GitHub](https://github.com/Samuel-Urrego) · [LinkedIn](https://linkedin.com/in/samuelurrego)
