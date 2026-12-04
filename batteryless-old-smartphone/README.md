# WSSL Research Showcase

A static website for the Wireless and Sensor Systems Lab's research into reusing retired smartphones for environmental monitoring. This repository contains the redesign.

## Run locally

From the project directory, start Python's built-in static file server:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>. No build step, package installation, or framework is required. You can also open `index.html` directly, though a local server more closely matches static hosting.

## Project files

- `index.html` contains the page content, metadata, and inline JavaScript for the mobile menu and hero animation.
- `style.css` contains layout, visual styling, responsive rules, opening transitions, and reduced-motion behavior.
- `assets/` contains lab photographs, portraits, logos, and research figures. The page uses files from the top level, `assets/optimized/`, and `assets/research-figures/`.
- Content handoff notes and draft figure PDFs are kept on the `handoff-notes` branch, not on `main`. `main` is copied to a public website, so keep internal material off it.

The site requests Inter from Google Fonts and uses a system font fallback. It has no third-party JavaScript or backend. To prepare a static release, keep `index.html`, `style.css`, and the referenced assets together with their relative paths intact. Confirm the publishing repository or hosting workflow with the site owner before release.
