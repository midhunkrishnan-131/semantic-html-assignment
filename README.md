# Semantic HTML & Accessibility Assignment

An accessible, zero-`<div>` educational web page (*Why Semantic HTML Matters | Accessibility Guide*) demonstrating semantic HTML5 landmarks, clean heading hierarchy, accessible images, scoped data tables, keyboard navigation, and script loading behavior (`inline` vs. `async` vs. `defer`).

## Key Highlights

- **Pure Semantic Landmarks:** Uses `<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, `<aside>`, `<figure>`, `<figcaption>`, `<time>`, and `<footer>` with zero `<div>` elements.
- **Logical Heading Outline:** Single `<h1>` followed by sequential `<h2>` and `<h3>` sections with no skipped levels.
- **Accessible Media:** Informative SVG diagrams include descriptive `alt` text; decorative SVG uses `alt=""` so screen readers ignore it.
- **Structured Data Table:** Includes `<caption>`, `<thead>`, `<tbody>`, and `<th scope="col">` / `<th scope="row">`.
- **Keyboard Accessibility:** First-focusable `.skip-link` to `#main-content` and high-visibility `:focus-visible` outlines.
- **Script Execution Demo:** Compares inline script, `async` external script (`async.js`), and `defer` external script (`defer.js`) via timestamped console logs.

## Repository Structure

```text
.
├── index.html                # Semantic HTML5 accessibility guide
├── async.js                  # External script loaded with `async`
├── defer.js                  # External script loaded with `defer`
├── images/
│   ├── code.svg              # Semantic element diagram
│   ├── structure.svg         # Page landmark diagram
│   ├── headings.svg          # Heading outline diagram
│   ├── keyboard.svg          # Keyboard navigation illustration
│   └── decorative.svg        # Decorative graphic (alt="")
├── FINAL-AUDIT-REPORT.txt    # Accessibility & structure audit checklist
└── package.json              # Package metadata
```

## Viewing Locally

Open [`index.html`](index.html) directly in a browser, or serve the folder locally:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000/` and open DevTools Console to observe the inline, `async`, and `defer` script execution timestamps.
