# BuildWise AI — GitHub Pages Frontend

A responsive bilingual (English/Arabic) engineering innovation website. This package contains the **website frontend only**; AI generation is intentionally left disconnected until the Cloudflare AI backend is added later.

## Files
- `index.html` — page structure and the three project modules.
- `style.css` — responsive layout, visual effects, and light/dark themes.
- `app.js` — navigation, language switch, theme switch, settings, and the future backend connection.
- `assets/engineer-visual.webp` — custom engineering / AI / computer-science hero artwork.

## Publish with GitHub Pages
1. Extract this ZIP on your computer.
2. Create a **Public** repository on GitHub (for example, `buildwise-ai`).
3. Open the extracted `BuildWise_AI` folder.
4. Upload the **contents** of that folder to the repository root. Upload `index.html`, `style.css`, `app.js`, both README files, `.nojekyll`, `.gitignore`, and the entire `assets` folder. Do not upload only the ZIP file.
5. Select **Commit changes**.
6. Open repository **Settings → Pages**.
7. Under **Build and deployment**, select **Deploy from a branch**.
8. Select branch `main` and folder `/(root)`, then press **Save**.
9. Wait for GitHub Pages to publish, then open the website URL shown in Settings → Pages.

## Important
- The interface, navigation, language switch, and theme switch work without a backend.
- The three AI modules are prepared visually, but their Generate/Plan/Review actions will show that the AI backend is not connected until we deploy and connect the Cloudflare Worker.
- Never put API keys or private credentials in `app.js`, `index.html`, or any GitHub file.
- Use fictional project information. AI feedback is educational and is not professional engineering approval.
