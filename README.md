# Learn API Design

An English-language website: Designing APIs that are easy to use. Each chapter provides a concise explanation, small runnable examples together with their expected output, and a summary.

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
| `getting-started/` | Resources and URLs, The Right Method and Status Code |
| `requests/` | Pagination and Filters, Input Validation |
| `contract/` | A Consistent Error Format, Versioning Without Breaking Clients, Backward Compatibility |
| `reliability/` | Idempotency for POST Requests, Rate Limiting and Polite Retries, Reliable Webhooks |
| `security/` | Authentication and Authorization, Input Limits and Mass Assignment |
| `docs/` | A Testable OpenAPI Contract, APIs That Work Well for AI Agents, Deprecation and Changelogs |

The order of chapters in the sidebar is controlled by `sidebar.order` in each file's frontmatter.

## Deploying to GitHub Pages

1. Push this repository to GitHub under the name **`learn-api-design`**. The name must match `base` in `astro.config.mjs`.
2. In the repository settings, go to **Settings > Pages > Build and deployment** and set **Source** to **GitHub Actions**.
3. Every push to the `main` branch runs `.github/workflows/deploy.yml`, and the site is published at `https://ko-learn.github.io/learn-api-design/`.
