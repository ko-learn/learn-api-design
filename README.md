# Learn API Design

An Indonesian-language website: Merancang API yang enak dipakai. Each chapter provides a concise explanation, small runnable examples together with their expected output, and a summary.

Built with [Astro](https://astro.build) and [Starlight](https://starlight.astro.build). The site is published at https://ko-learn.github.io/learn-api-design/.

## Running locally

```bash
npm install
npm run dev             # http://localhost:4321/learn-api-design/
npm run build           # output in dist/
npm run preview
npm run lint            # checks the lessons (structure, length, register, links)
npm run check:examples  # runs the examples in the lessons and compares their output
```

`check:examples` requires Node.js 22.13 or later and Bash.

## Content structure

The lessons are located in `src/content/docs/`, with one folder per section:

| Folder | Topics |
|---|---|
| `getting-started/` | Resource dan URL, Method dan Status Code yang Tepat |
| `requests/` | Pagination dan Filter, Validasi Input |
| `contract/` | Format Error yang Konsisten, Versioning Tanpa Merusak Klien, Kompatibilitas ke Belakang |
| `reliability/` | Idempotency pada Permintaan POST, Rate Limiting dan Retry yang Sopan, Webhook yang Bisa Diandalkan |
| `security/` | Autentikasi dan Otorisasi, Batas Input dan Mass Assignment |
| `docs/` | Kontrak OpenAPI yang Bisa Diuji, API yang Ramah untuk AI Agent, Deprecation dan Changelog |

The order of chapters in the sidebar is controlled by `sidebar.order` in each file's frontmatter.

## Deploying to GitHub Pages

1. Push this repository to GitHub under the name **`learn-api-design`**. The name must match `base` in `astro.config.mjs`.
2. In the repository settings, go to **Settings > Pages > Build and deployment** and set **Source** to **GitHub Actions**.
3. Every push to the `main` branch runs `.github/workflows/deploy.yml`, and the site is published at `https://ko-learn.github.io/learn-api-design/`.
