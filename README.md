# ResumeGame — Hritaranjan De Portfolio

An interactive, zero-dependency HTML5 canvas runner-game portfolio for **Hritaranjan De** (with a toggleable classic scrolling view).

## Controls

- **Jump / Double Jump:** `Space` or `↑` (or tap on touch devices)
- **Slide:** `↓` (or swipe down on touch devices)
- **Classic View / Chill Mode:** Available from the title screen and in-game HUD

## Run Locally

This is a static site with no build step required. You can open `index.html` directly in a browser or serve it with any local HTTP server:

```bash
# Using Python
python -m http.server 8000

# Or using Node.js
npm run dev
# (runs: npx --yes serve -l 3000 .)
```

Then visit `http://localhost:8000` (Python) or `http://localhost:3000` (Node.js).

## Repository Files

- `index.html` — Web entry point served at `/`
- `Hritaranjan De Portfolio.html` — Original standalone portfolio HTML file
- `.github/workflows/deploy.yml` — GitHub Actions workflow for GitHub Pages
- `.nojekyll` — Disables Jekyll processing on GitHub Pages
- `vercel.json` / `netlify.toml` — Static deployment configuration for Vercel and Netlify
- `package.json` — Convenience local dev/start scripts
- `.gitignore` — Ignores OS, editor, and local tooling files

## Deployment

### GitHub Pages (Included Workflow)

1. Push to `main`.
2. In your GitHub repository, open **Settings → Pages**.
3. Under **Build and deployment → Source**, select **GitHub Actions**.
4. The workflow in `.github/workflows/deploy.yml` will deploy the site automatically to `https://hrt16.github.io/ResumeGame/`.

### Vercel / Netlify

Connect the repository directly—no build command is required, and the publish/output directory is `.` (configured in `vercel.json` and `netlify.toml`).
