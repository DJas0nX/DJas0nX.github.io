# Personal website — Gengyan (Jason) Xia

Plain HTML/CSS, no build step. Files:

- `index.html`: all page content (edit text here)
- `style.css`: styling, light and dark themes
- `assets/photo.jpg`: headshot
- `assets/CV_Gengyan_Xia.pdf`: CV linked from the page (replace when the CV changes)

## Publish on GitHub Pages (free, URL: https://djas0nx.github.io)

1. On GitHub, create a **public** repository named exactly `DJas0nX.github.io`.
2. Upload everything in this folder (keep the `assets/` folder) to the repository root.
   Website: **Add file → Upload files**. Or with git:
   ```
   git init
   git add .
   git commit -m "Personal website"
   git branch -M main
   git remote add origin https://github.com/DJas0nX/DJas0nX.github.io.git
   git push -u origin main
   ```
3. In the repository: **Settings → Pages → Build and deployment → Deploy from a branch → `main` / root**.
4. After about a minute the site is live at https://djas0nx.github.io.

## Updating

- New CV: replace `assets/CV_Gengyan_Xia.pdf` (same file name) and push.
- News: add a new `<li>` at the top of the News list in `index.html`.
