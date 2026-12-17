# Sona M S — Portfolio Website

A responsive, single-page developer portfolio built with HTML, CSS and vanilla JavaScript, with Vite included for local development and production builds.

## Run locally

1. Install Node.js (LTS).
2. Open this folder in a terminal.
3. Run:

```bash
npm install
npm run dev
```

Open the local URL printed by Vite.

## Build

```bash
npm run build
```

The production website will be generated in `dist/`.

## Deploy to Vercel

1. Create a GitHub repository and upload the contents of this folder.
2. In Vercel, select **Add New → Project** and import the repository.
3. Framework preset: **Vite**.
4. Build command: `npm run build`
5. Output directory: `dist`
6. Deploy.

The included `vercel.json` supports direct page refreshes.

## Deploy with GitHub Pages

For GitHub Pages, update `base` in `vite.config.js` to your repository path (for example `/sona-portfolio/`), run `npm run build`, and publish the `dist/` folder using GitHub Actions or a Pages deployment workflow.

## Customize

- Main content and project links: `index.html`
- Colors, typography, layout and responsive styling: `assets/css/style.css`
- Navigation, scroll progress and reveal animations: `assets/js/main.js`
- Favicon: `assets/icons/favicon.svg`

## Notes

- This is a fresh, independently deployable implementation based on the portfolio and CV details available in the conversation.
- Project artwork is created with CSS, so no third-party image files are required.
- Google Fonts are loaded online; system fallback fonts are provided.
- Review the experience dates and contact details before publishing.
