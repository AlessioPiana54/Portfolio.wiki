# Local development and deploy

## Requirements

- Node.js **22** or newer
- npm

## Commands

| Command | What it does |
| :--- | :--- |
| `npm install` | Installs the dependencies |
| `npm run dev` | Development server at `http://localhost:4321/Portfolio/` |
| `npm run build` | Generates the static site in `dist/` |
| `npm run preview` | Serves the `dist/` build to test it as in production |
| `npm run check` | Type-checks `.astro` and `.ts` files and validates the content |

> In development, if you replace an image keeping the same file name, the browser may keep showing the old one from its cache: reload with **Ctrl+Shift+R**. In production this doesn't happen, because optimised images have a hash in their name.

## Branch

The only branch is **`Website`**: it holds the site's code and is the one that gets published.

## Deploy

The `.github/workflows/deploy.yml` workflow runs **on every push to `Website`** (or manually, with *Run workflow*):

```mermaid
graph LR
    P[push to Website] --> B[build<br/>withastro/action · Node 22]
    B --> D[deploy<br/>actions/deploy-pages]
    D --> S[alessiopiana54.github.io/Portfolio]
```

1. **build**: checks out the code, installs dependencies and runs `astro build` with `withastro/action@v3`.
2. **deploy**: publishes the artifact to GitHub Pages (`github-pages` environment).

Deploys don't overlap (`concurrency: pages`) and a running one is not cancelled by a new one.

### One-time setup on GitHub

- **Settings → Pages → Build and deployment → Source: GitHub Actions**.
- If publishing fails with an environment error, the `Website` branch must be allowed in **Settings → Environments → github-pages → Deployment branches**.

### Checking a deploy

- The repository's **Actions** tab shows the result of every run.
- After a deploy, Safari on iPhone may still show the cached version: reload the page or open it in a private tab.

## Custom domain

In `astro.config.mjs` set `site` to the domain and `base` to `'/'`, then configure the domain in **Settings → Pages**. Internal links don't need to change: they are all built with `url()`.
