# Contributing to Privacy Policy Pages

These are small, deliberately boring static pages — that is the point. Useful contributions are corrections, not features.

## Good contributions

- **A broken or outdated link**, a page that does not load over HTTPS, or text that no longer matches what the app actually does.
- **Accessibility fixes** — headings, contrast, `<html lang>` attributes, keyboard-reachable links.
- **Translations** of a policy page into Arabic or English, kept in a separate file so the original stays canonical.

## Please do not

- Add analytics, tracking pixels, fonts from a CDN, or any external script. These pages must stay request-free beyond the HTML itself.
- Commit credentials, tokens, or real user data.
- Change the legal meaning of a policy without the maintainer's review — open an issue first.

## Workflow

```bash
git clone https://github.com/abodjmal2004/Privacy-Policy-URL.git
cd Privacy-Policy-URL
python3 -m http.server 8000
```

Check both the root page and `http://localhost:8000/nour-islam/` before opening a pull request, then keep relative links intact so GitHub Pages serves the pages correctly under the `/Privacy-Policy-URL/` subpath.

Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/) (`docs:`, `fix:`, `feat:`). By contributing you agree to follow the [Code of Conduct](CODE_OF_CONDUCT.md).
