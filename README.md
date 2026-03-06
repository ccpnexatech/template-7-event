# Event Landing Page Template (HTML/CSS/JS)

A professional, conversion-focused landing page template for workshops, conferences, seminars, and live events.

## Project Structure

```text
/
├── index.html
├── assets/
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   └── main.js
│   └── img/
│       ├── hero-banner.svg
│       ├── speaker-1.svg
│       ├── speaker-2.svg
│       └── speaker-3.svg
└── README.md
```

## How to Edit Event Data

Open `index.html` and update these key sections:

- **Event name, date, and location:** inside the Hero section near the top.
- **Page SEO title and description:** in the `<head>` tags (`<title>`, `meta name="description"`, Open Graph tags).
- **Event details and value proposition:** in the About, Benefits, and Final CTA sections.
- **Registration link and ticket price:** in the `#register` section.

## How to Update Speakers

In `index.html`, find the `#speakers` section.

Each speaker is an `<article class="speaker-card">` with:

- `img src` (speaker image path)
- `<h3>` (name)
- `.speaker-role` paragraph (title/role)
- description paragraph

You can duplicate or remove cards to keep between 2 and 6 speakers.

## How to Update the Agenda

In `index.html`, find the `#agenda` section.

Each schedule entry is a `<article class="timeline-item">` containing:

- `.time` paragraph
- session title (`<h3>`)
- speaker/host details paragraph

Add, remove, or reorder timeline items as needed.

## How to Change Colors

Edit the CSS variables at the top of `assets/css/style.css`:

- `--color-primary`
- `--color-secondary`
- `--color-accent`
- `--color-bg`
- `--color-text`
- `--color-muted`

These six variables control the full site color system.

## JavaScript Behavior

`assets/js/main.js` handles:

- Mobile menu toggle
- FAQ accordion interaction
- Fade-in on scroll animations (with reduced-motion support)

No backend is required.

## Deploy to GitHub Pages

1. Push this project to a GitHub repository.
2. In GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, choose:
   - **Source:** Deploy from a branch
   - **Branch:** `main` (or your default branch)
   - **Folder:** `/ (root)`
4. Save and wait for deployment.
5. GitHub will provide a public URL for your landing page.

## Notes

- Built with plain HTML, CSS, and vanilla JavaScript.
- Optimized for fast static hosting and GitHub Pages compatibility.
- All CTAs currently use placeholder links—replace with your real registration destination.
