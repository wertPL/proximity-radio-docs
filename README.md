# Proximity Radio Documentation

Public documentation for Proximity Radio Free and Pro.

## Local build and preview

```powershell
py build.py
py -m http.server --directory site 8000
```

Open `http://127.0.0.1:8000`.

## Deployment

Every push to `main` builds the static site with `build.py` and publishes `site/` through GitHub Pages. In the GitHub repository, set **Settings → Pages → Build and deployment → Source** to **GitHub Actions**.
