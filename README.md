# Sajlal – Portfolio

Personal portfolio of Sajlal (SJ), Product Designer. Plain HTML, CSS and JavaScript: no build step and no dependencies.

## Files

| File | What it is |
|---|---|
| `index.html` | Home page: nav, hero, About, Selected Works, footer (with the basketball game) |
| `clearscrap.html` | ClearScrap case study, opened from its Work card |
| `cs-*.jpg`, `cs-*.png`, `cs-*.webp`, `cs-scale.svg` | Images used by the case study |
| `.nojekyll` | Tells GitHub Pages to serve the files exactly as they are |

## Put it online with GitHub Pages

1. Create a new repository on GitHub, for example `portfolio`.
2. Upload every file in this folder to the top level of the repository (not inside a sub-folder).
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick the `main` branch and the `/ (root)` folder, then **Save**.
5. After a minute or two the site is live at `https://<your-username>.github.io/portfolio/`.

To use the address `https://<your-username>.github.io/` instead, name the repository `<your-username>.github.io`.

## Preview on your computer

Open `index.html` in a browser. The ClearScrap case study loads in a frame, and some browsers block that for files opened directly from disk. If it stays blank, run a small local server in this folder:

```
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Notes

- Fonts (Manrope, Instrument Serif) load from Google Fonts, so the site needs an internet connection to look right.
- The case study's working notes are hidden in this build.
