# Agile Proactive Cybercrime Evidence Analysis — Demo

## Run locally
1. Extract this ZIP.
2. Open `index.html` in Chrome, Edge, Firefox or Safari.
3. Click **Load sample records** and then **Run forensic analysis**.
4. Upload a CSV to test your own records. The app runs in the browser; the CSV is not sent to a server.

## Publish a public demo URL (free)
### Netlify Drop
1. Open https://app.netlify.com/drop
2. Sign in or create a free account.
3. Drag the extracted `cyber_forensics_demo` folder onto the page.
4. Netlify will provide a public `https://....netlify.app` URL. Open it in an incognito window to verify before sharing with your guide.

### GitHub Pages
1. Create a GitHub repository, e.g. `agile-cyber-forensics-demo`.
2. Upload `index.html`, `README.md`, and `ALGORITHM.md` to the repository root.
3. In repository Settings → Pages, choose deploy from branch `main`, folder `/ (root)`, then Save.
4. Wait for GitHub Pages to publish and copy the URL shown there.

## Important academic scope
This is a student-built, explainable, rule-based prototype demonstrating the five workflow stages. It is not a reproduction of the published paper's T5/BLOOM/GPT-Neo pipeline and does not claim the paper's reported 95%/94%/96% results. The included sample records are synthetic examples, not actual UNSW-NB15 rows. For a research evaluation, obtain the official dataset, document preprocessing, split training/testing data, define metrics, and compare predictions with ground-truth labels.

## Suggested viva explanation
"We built a working prototype to demonstrate the five-stage workflow. It accepts network-flow CSV records, calculates an explainable heuristic risk score, extracts flagged rows, generates recommendations, performs a simple evidence-support check, and creates a report. This prototype demonstrates the workflow; integrating and evaluating the original LLMs is future implementation work."
