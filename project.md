# chrono-corner · Project guide

A front-end concept site for a luxury watch store, built with React and Vite: a video-led home page, a product gallery page, and an about page, styled with Bootstrap and custom CSS.

[Open the README](./README.md)

## How the pieces fit together

The active storefront lives under watch_project. BrowserRouter maps both the root and /Home to Home, with /Products and /About as separate views. A static host needs an index fallback for direct visits to those paths.

## Workflow and verification

Open the watch showcase. Choose a destination.

| Decision | Yes | No |
| --- | --- | --- |
| Browse products? | View the gallery | Read the brand story |

### Suggested check

Serve the Vite project and visit all three views. Check media paths on a case-sensitive host and confirm the gallery works without video autoplay. No checkout service is implied.

## Package scripts

Use the package directory shown for each script.

- [watch_project/package.json](./watch_project/package.json) — `dev`, `build`, `lint`, `preview`

## Source map

| Directory | Files |
| --- | --- |
| `.` | [package.json](./package.json) |
| `watch_project` | [README.md](./watch_project/README.md) · [index.html](./watch_project/index.html) · [package.json](./watch_project/package.json) · [vite.config.js](./watch_project/vite.config.js) |
| `watch_project/src` | [App.jsx](./watch_project/src/App.jsx) · [main.jsx](./watch_project/src/main.jsx) |
| `watch_project/src/component` | [About.tsx](./watch_project/src/component/About.tsx) · [Home.tsx](./watch_project/src/component/Home.tsx) · [Products.tsx](./watch_project/src/component/Products.tsx) |
