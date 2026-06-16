# Nexacare Business Website Frontend

A static HTML/CSS frontend website for Nexacare. The site is built with plain HTML, CSS, and optional client-side JavaScript. No backend or server-side framework is required to run this project.

## Entry Point

- `src/index.html`

Open this file in your browser to view the site.

## Project Structure

- `src/`
  - `index.html` — main entry point
  - `about.html`, `blogs.html`, `contact.html`, `projects.html`, `services.html` — site pages
  - `assets/` — icons, images, and static frontend assets
- `public/` — utility files for deployment or placeholders
- `docs/` — project documentation and references
- `netlify.toml` — static site deployment configuration

## Preview Locally

Open `src/index.html` directly in your browser, or use a simple local server for the best experience.

### Option 1: Open directly

- Double-click `src/index.html` or use your browser's "Open File" feature.

### Option 2: Use a local static server

From the project root, run one of these commands:

```bash
# Python 3
python -m http.server 8000
```

Then open:

```text
http://localhost:8000/src/index.html
```

### Option 3: Use VS Code Live Server

If you have the Live Server extension installed, open the `src` folder and launch Live Server on `src/index.html`.

## Deployment

This repository is ready for static hosting on platforms like Netlify, Vercel, GitHub Pages, or any static web host.

- Ensure the site is served from the `src` folder or configure your host to use `src/index.html` as the entry point.
- No build step is required.

## Notes

- The site is intended as a static frontend website.
- All routing in this project is based on static HTML pages.
- Use asset paths relative to the `src` folder when editing pages.

## Contact

For changes or updates, edit the HTML and CSS files in `src/` and refresh the browser to preview.

## Production Deployment

For production:

1. Set `FLASK_ENV=production`
2. Use strong `SECRET_KEY` (generate with `python -c "import os; print(os.urandom(24).hex())"`)
3. Switch to PostgreSQL: `DATABASE_URL=postgresql://...`
4. Use gunicorn: `pip install gunicorn && gunicorn app:app`
5. Set up SSL/TLS with nginx or Apache
6. Configure proper email credentials
7. Update CORS_ORIGINS with production domain
8. Keep `.env` secure (never commit to git)

## Development

### Creating Migrations

If using Alembic for database migrations:

```bash
pip install Flask-Migrate
flask db init
flask db migrate -m "description"
flask db upgrade
```

### Running Tests

```bash
pip install pytest pytest-flask
pytest
```

## Support

For issues or feature requests, contact Geoffrey Akoo or check the GitHub repository.

## License

© 2024 Geoffrey Akoo. All rights reserved.
