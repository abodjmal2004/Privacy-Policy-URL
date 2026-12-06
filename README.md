# Privacy Policy Pages

> The public privacy policy and account-deletion pages for my apps and automations, published as plain static HTML on GitHub Pages.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![HTML](https://img.shields.io/badge/HTML5-static%20site-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![GitHub Pages](https://img.shields.io/badge/Hosted%20on-GitHub%20Pages-222?logo=github)](https://abodjmal2004.github.io/Privacy-Policy-URL/)

App stores, Meta's developer platform, and Google Play all require a reachable privacy policy and a way for users to request account deletion. This repository is where those pages live. There is no framework, no build step, and no backend — every page is a single self-contained HTML file that GitHub Pages serves directly.

## Live pages

| Page | URL | Language |
| --- | --- | --- |
| Meta app privacy policy | <https://abodjmal2004.github.io/Privacy-Policy-URL/> | English |
| Noor Al Islam privacy policy | <https://abodjmal2004.github.io/Privacy-Policy-URL/nour-islam/> | Arabic |
| Noor Al Islam account deletion | <https://abodjmal2004.github.io/Privacy-Policy-URL/nour-islam/delete.html> | Arabic |

## Project structure

```text
Privacy-Policy-URL/
├── index.html              # Meta app privacy policy (English)
├── Reposcse.html           # Historical copy of the same policy page
├── nour-islam/
│   ├── index.html          # Noor Al Islam privacy policy (Arabic)
│   ├── delete.html         # Account deletion instructions
│   └── README.md           # Component and request-flow notes
├── .github/ISSUE_TEMPLATE/ # Issue forms
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
└── LICENSE
```

## Editing a page

1. Edit the HTML directly — styles are inline in each file so the pages render identically everywhere.
2. Preview locally before pushing:

   ```bash
   python3 -m http.server 8000
   # open http://localhost:8000/ and http://localhost:8000/nour-islam/
   ```

3. Commit to `main`. GitHub Pages is configured to build from the repository root, so changes go live on the next build (usually under a minute).

Keep relative links (`delete.html`, `../`) intact so pages keep working under the `/Privacy-Policy-URL/` subpath.

## Privacy notes for contributors

These pages intentionally contain **no JavaScript, no analytics, no cookies, and no third-party requests**. The deletion page opens WhatsApp; it does not delete an account by itself — the developer verifies ownership manually, as described on the page. Please keep it that way, and never commit tokens, credentials, or real user data.

## Contributing

Corrections — a broken link, a policy that no longer matches what an app does, a missing translation — are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md).

## License

Released under the [MIT License](LICENSE) — Copyright (c) 2026 Abd Alrahman Shohada.
