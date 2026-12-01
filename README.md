# Chem Clash (MAPECON)

Landscape match-3 game: the MAPECON technician faces ONE pest per round. Day turns to night as you win.

## Put it online (GitHub Pages)
1. Upload every file and the `icons` folder in this folder to your GitHub repo (replace old files).
2. Repo Settings > Pages > Deploy from branch > main > root.
3. Open `index.html` and paste your Apps Script link in `window.MFF_API = "";` (between the quotes).

## Leaderboard (Apps Script)
1. New Apps Script project. Add Code.gs, Index.html, Styles.html, Scripts.html (from the `chem-clash` folder).
2. Deploy > New deployment > Web app > Execute as: Me, Who has access: Anyone.
3. Copy the web-app link into `MFF_API` above. A sheet named "Chem Clash" is created on the first score.
