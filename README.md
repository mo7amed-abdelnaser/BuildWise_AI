# BuildWise AI — Engineering Intelligence Workspace

A responsive bilingual (English/Arabic) engineering concept-development frontend.

## Included modules
- AI concept studio — structured engineering brief generation.
- Component & BOM planner — preliminary component schedule generation.
- Design assurance — preliminary risk and verification review.
- Engineering toolkit — Ohm's law, DC power, unit conversion, rectangle geometry.
- Project Vault — saves generated results in browser localStorage and exports JSON.
- Engineering library — links to selected public technical references.
- Dark/light themes and RTL Arabic layout.

## Run locally
Open `index.html` in a modern browser, or serve this folder with GitHub Pages.

## Connect AI
Open Settings in the website and enter your Cloudflare Worker endpoint. The frontend sends POST JSON payloads with `task` (`idea`, `components`, or `review`) and `input` plus the selected options. Expected response may contain `result`, `text`, `output`, or `response`.

**Never put private API keys in frontend files.** Keep model credentials and provider calls in a server-side Worker.

## Engineering disclaimer
This is an educational concept-development workspace. Quick utilities are limited to basic transparent calculations. AI output and calculations are not engineering certification, safety approval, professional design review, or a substitute for applicable codes, primary references, datasheets, validated calculations, testing, and qualified engineering judgment.

## Publish on GitHub Pages
Upload the contents of this folder to the repository root. In repository Settings → Pages, select deployment from the main branch and root folder.
