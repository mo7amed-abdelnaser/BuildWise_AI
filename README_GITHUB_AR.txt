# BuildWise AI — GitHub Pages

## IMPORTANT: upload the CONTENTS of this folder to the repository root
After extraction, `index.html` must sit directly in the repository root, beside `css/`, `js/`, and `assets/`.

Correct:
- index.html
- css/style.css
- js/app.js
- assets/...

Incorrect:
- BuildWise_AI_GitHub/index.html  (nested one folder too deep)

Then in GitHub: Settings → Pages → Deploy from a branch → choose `main` and `/(root)` → Save.
Wait for deployment, then hard refresh with Ctrl+F5.

All local CSS, JS and image references use relative `./` paths so they work under a project URL such as `/BuildWise_AI/`.
