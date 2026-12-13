# RedVector
**Adversary Intelligence Lab** — an educational red/purple-team simulation by Aayushi Singh.

[![Release](https://img.shields.io/github/v/release/Aayushisingh001/RedVector?color=orange)](https://github.com/Aayushisingh001/RedVector/releases/latest)
[![Tests](https://github.com/Aayushisingh001/RedVector/actions/workflows/test.yml/badge.svg)](https://github.com/Aayushisingh001/RedVector/actions/workflows/test.yml)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Live Demo](https://img.shields.io/badge/Live-Demo-brightgreen)](https://aayushisingh001.github.io/RedVector/)
Open `index.html` in a browser. No installation, account, server or network scan required. For GitHub Pages, upload the contents to a repository, then enable Pages from main / root.

## Features
- Synthetic control model with interactive weighted risk and coverage.
- Conceptual attack path and defensive recommendations.
- Illustrative MITRE ATT&CK associations.
- Local pasted HTTP header presence review.
- JSON report export and learning explanations.

## Architecture
`index.html` → `app.js` (DOM and events) → `engine.js` (pure assessment functions). CSS handles responsive presentation. No external runtime dependencies. State is in memory; exports are explicit.

## Learning guide
1. Open the lab and observe the initial score of 75. Enable access control: score decreases by 30. Explain why weights are assumptions, not measured risk.
2. Read `engine.js`: filtering is O(n), summing is O(n). Add a test for one missing control.
3. Read `app.js`: event handlers update state and render text using textContent. Explain why this avoids interpreting pasted content as HTML.
4. Review sample headers and explain why presence does not prove effective configuration.
5. Compare ATT&CK T1078, T1190 and T1021 using https://attack.mitre.org/.

## Tests
With Node.js installed: `node test.js` and `node --check app.js`. GitHub Actions runs these on pushes and pull requests.

## Limitations
No actual exploitation, live scanning, validated attack graph, CVSS, persistent storage or PDF reports. Header checks are presence-only and not a security certification. Use authorised data only; do not paste secrets. AI-assisted development; review and understand code before claiming proficiency.

## Portfolio description
Built an AI-assisted browser-based educational security lab modelling control gaps, weighted risk and defensive recommendations, with local header review and JSON export.
