# Nexacare Static Frontend Website

A clean static frontend website built with HTML, CSS, and JavaScript. The website entry files live inside the `/src` directory.

## Overview

This repository contains a static business website for Nexacare. The project is designed for client-side rendering only and does not require Flask, Python, or any backend installation.

## Entry Point

- `src/index.html`

Open this file directly in the browser or serve it from `/src` using a static host.

## Project Structure

- `src/`
  - `index.html` — main landing page
  - `about.html`, `blogs.html`, `contact.html`, `projects.html`, `services.html` — additional content pages
  - `assets/` — images, icons, and supporting frontend files
- `public/` — deployment utilities or placeholders
- `docs/` — additional documentation and reference material
- `netlify.toml` — static hosting configuration for Netlify

## Local Preview

### Option 1: Open directly

- Open `src/index.html` in your browser.

### Option 2: Static server

From the project root, run a simple server and point it to the `src` folder.

```bash
# From repository root
python -m http.server 8000
```

Then visit:

```text
http://localhost:8000/src/index.html
```

### Option 3: VS Code Live Server

- Open the `src` folder in VS Code
- Launch Live Server on `src/index.html`

## Deployment

This site is ready for static hosting.

Recommended hosts:

- Netlify
- Vercel
- GitHub Pages
- Any static file hosting provider

When deploying, make sure the host is configured to serve `src/index.html` as the site entry point.

## Editing Content

- Update HTML structure in `src/*.html`
- Update styles in linked CSS files inside `src/`
- Update visuals and icons inside `src/assets/`
- Use relative asset paths from the `src` directory

## Notes

- The site is purely frontend and static.
- No backend dependencies are required.
- All page routing is based on static HTML pages.

## License

Use this project as the basis for Nexacare website updates and deployment.
