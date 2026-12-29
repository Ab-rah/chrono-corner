# Chrono Corner — Watch Storefront Concept

A front-end concept site for a luxury watch store, built with React and Vite: a video-led home page, a product gallery page, and an about page, styled with Bootstrap and custom CSS.

> **Status:** Front-end learning / concept project (2024). It is a static showcase — there is no catalogue backend, cart, checkout, search, or account system, and product copy is placeholder text.

[Project guide and source map](./project.md)

## Pages

```mermaid
flowchart LR
    App[React Router] --> Home["/ and /Home<br/>hero video + image collage"]
    App --> Products["/Products<br/>watch gallery grid"]
    App --> About["/About<br/>brand story"]
```

- **Home** — full-width autoplaying hero video with overlay headline, an image/video collage, and a "New Watches 2024" banner.
- **Products** — grid of watch product cards (images with placeholder descriptions) and a search box in the navbar (visual only, not wired to any filtering).
- **About** — brand-story copy over a banner image.

Each page renders its own Bootstrap navbar; navigation mixes React Router links with plain anchors.

## Workflow and verification

```mermaid
flowchart TD
    A(["Open the watch showcase"]) --> B["Choose a destination"]
    B --> C{"Browse products?"}
    C -->|Yes| D["View the gallery"]
    C -->|No| E["Read the brand story"]
    style A fill:#164e63,color:#fff,stroke:#0891b2
    style C fill:#fef3c7,color:#78350f,stroke:#b45309
```

**Suggested check** — Serve the Vite project and visit all three views. Check media paths on a case-sensitive host and confirm the gallery works without video autoplay. No checkout service is implied.

## Tech stack

- React 18 + Vite 5
- React Router 6
- Bootstrap 5 / React-Bootstrap
- Custom CSS (`App.css`, `index.css`), Bebas Neue display font
- Page components are written as `.tsx` files inside an otherwise JavaScript Vite template (no TypeScript configuration is committed)

## Setup

The application lives in the `watch_project/` subfolder:

```bash
cd watch_project
npm install
npm run dev
```

Other scripts: `npm run build`, `npm run preview`, `npm run lint`.

> **Known setup issue:** `bootstrap` and `react-bootstrap` are declared in the repository-root `package.json`, not in `watch_project/package.json`, even though the app imports them. A clean install inside `watch_project/` alone will not resolve those imports — install at the repository root as well, or move the dependencies into `watch_project/package.json`. The `firebase` dependency in `watch_project` is not used by the current code.

## Project structure

```text
.
├── package.json              # Bootstrap / React-Bootstrap / router deps (see note above)
└── watch_project/            # The Vite React app
    ├── index.html            # Bootstrap CDN, fonts, page title
    ├── vite.config.js
    └── src/
        ├── main.jsx          # Entry point
        ├── App.jsx           # Routes: Home, Products, About
        ├── component/        # Home.tsx, Products.tsx, About.tsx
        └── assets/images/    # Watch photography and videos
```

## Limitations / clean-up notes

- `node_modules/` and a ~27 MB `dist.zip` build archive are committed to the repository; both should be removed and covered by `.gitignore`.
- Product names, prices, and descriptions are placeholders; there is no product data model.
- Brand photography/video assets are third-party marketing material — check usage rights before any public or commercial deployment.
- No tests; accessibility basics (meaningful `alt` text, heading order) need attention.

## Component architecture

```mermaid
flowchart TD
    A["Vite entry"] --> B["React Router"]
    B --> C["Home and About"]
    B --> D["Products gallery"]
    style B fill:#164e63,color:#fff,stroke:#0891b2
```
