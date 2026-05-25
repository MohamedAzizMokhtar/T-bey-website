# T-Bey Website

Static website for Tunisian food and drinks with a home page, food catalog, drinks catalog, and login/register screens.

## Structure
- `htmlfiles/` page HTML (entry: `home.html`)
- `cssfiles/` styles
- `assets/` images and icons

## Run locally
You can open `index.html` directly, or use a simple local server.

### Option 1: open directly
- Double-click `index.html`

### Option 2: local server (recommended)
```bash
python -m http.server 8000
```
Then open http://localhost:8000/ (redirects to `home.html`).

## Notes
- This is a static site (no backend).
- Uses CDN Bootstrap and local Font Awesome.
