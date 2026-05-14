# Agency Landing Page

Responsive landing page built from the Figma community design **"Agency Landing Page"** ([source](https://www.figma.com/design/C1kcQ9ueT0kThDwFaBiRqY/Agency-Landing-Page--Community-)).

## Stack

- **HTML5** — semantic markup (`<header>`, `<main>` with `<section>`s, `<footer>`)
- **SASS / SCSS** — modular partials (one per section), variables, mixins
- **CSS** — compiled output, mobile-first responsive
- **Google Fonts** — Manrope (display, replacing the paid "Ageo" used in the macro), DM Sans, Roboto
- **Font Awesome 6** — social icons

No JavaScript framework. Buttons, links, and the play button are styled but not wired to any backend (per requirements). Hover states are implemented for all interactive elements. The mobile menu uses a CSS-only hamburger toggle (`<input type="checkbox">` + `:checked`).

## Project structure

```
css_project/
├── index.html
├── css/
│   └── style.css              # compiled output (commit-friendly)
├── scss/
│   ├── style.scss             # entry point — @use's all partials
│   ├── _variables.scss        # colors, fonts, spacing, radius, shadows, breakpoints
│   ├── _mixins.scss           # btn-primary, btn-outline, card-shadow, breakpoints, eyebrow, headings
│   ├── _base.scss             # reset, body, link & image defaults
│   ├── _layout.scss           # .container, .visually-hidden
│   ├── _header.scss
│   ├── _hero.scss
│   ├── _services.scss
│   ├── _about.scss
│   ├── _testimonials.scss
│   ├── _team.scss
│   ├── _newsletter.scss
│   └── _footer.scss
├── assets/
│   ├── images/                # raster assets exported from Figma
│   ├── icons/                 # SVG icons exported from Figma
│   └── fonts/                 # (empty — fonts are loaded from Google Fonts)
├── package.json
└── README.md
```

## Getting started

### Option 1 — just open the page

`css/style.css` is already compiled and committed. You can simply open `index.html` in a browser:

```bash
xdg-open index.html         # Linux
open index.html             # macOS
start index.html            # Windows (cmd)
```

For best results (fonts, relative paths, Font Awesome from CDN) serve it via a local web server:

```bash
# Python 3 — no install required
python3 -m http.server 8000
# → visit http://localhost:8000
```

### Option 2 — recompile SASS yourself

If you want to modify the styles, install Dart Sass (one-time) and use the npm scripts:

```bash
npm install            # installs sass (devDependency)
npm run build          # one-shot compile → css/style.css
npm run watch          # rebuild on every save
npm run build:min      # minified production build
```

Alternatively, if you have Sass installed globally:

```bash
sass scss/style.scss css/style.css --style=expanded
```

## Responsive breakpoints

| Range | Layout |
|---|---|
| `≤ 640px` (Mobile) | Single column, hamburger menu, font sizes scale down via `clamp()`, cards stack |
| `641–1024px` (Tablet) | Two-column grids where it makes sense, header still horizontal |
| `≥ 1025px` (Desktop) | Matches the Figma macro — content `max-width: 1170px`, side gutter up to 135px |

## Design notes & deviations

- The Figma source provides only a single 1440 px desktop frame. Mobile and tablet layouts were designed to feel cohesive with the desktop; widths/spacing scale fluidly via `clamp()`.
- "Ageo" (paid font) is replaced with **Manrope** (open source, very similar geometric sans).
- The newsletter "browser-preview" illustration is a single PNG export from the design rather than the original 14 fragmented raster pieces — visually identical, simpler & faster.
- The two "OUR TEAM" eyebrows in the source design (one above the team, one above the newsletter) are clearly a duplication; the newsletter eyebrow is set to "Newsletter" instead. The H2 typo "Newsleter" is preserved verbatim from the macro.
- The hero decorative shape group is exported as a single SVG; the grey ellipse behind the photo is implemented with pure CSS (no asset).
- The video play button is a CSS triangle; the indigo circle is a styled `<span>`.
- Button rectangles, footer divider, and email-input pill are all CSS — no images.

## Browser support

Modern evergreen browsers (Chrome, Firefox, Safari, Edge — current and previous version). Uses `clamp()`, CSS custom properties via SASS, and `aspect-ratio` — all baseline supported.

## Credits

- Design: ["Agency Landing Page" community file on Figma](https://www.figma.com/design/C1kcQ9ueT0kThDwFaBiRqY/Agency-Landing-Page--Community-)
- Implementation: HTML / SCSS / CSS
- Fonts: [Manrope](https://fonts.google.com/specimen/Manrope), [DM Sans](https://fonts.google.com/specimen/DM+Sans), [Roboto](https://fonts.google.com/specimen/Roboto) — Google Fonts
- Icons: [Font Awesome 6](https://fontawesome.com/) — CDN
