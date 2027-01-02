# Contributing to ASTIK.OS Portfolio

Thanks for checking out this zero-dependency tactical HUD portfolio!

## Local Preview

Open `index.html` directly in a browser or serve locally with Python:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000/`.

## Validation

Run a quick structural and internal link check before opening a pull request:

```bash
python -c "from pathlib import Path; html = Path('index.html').read_text(encoding='utf-8'); assert '<!doctype html>' in html.lower() and '<title>' in html"
```

## Pull Request Guidelines

- Keep the application zero-dependency (vanilla HTML/CSS/JS inside `index.html`).
- Preserve keyboard accessibility, `prefers-reduced-motion` support, and mobile responsiveness.
- Verify all external repository links point to active URLs.
