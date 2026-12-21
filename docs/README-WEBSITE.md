# Portfolio website

This is a static website: it uses plain HTML, CSS, and JavaScript and does not need a build step, package installation, or runtime service.

## Run locally

Open `index.html` in a browser. For a local HTTP server, run Python from the repository root:

```sh
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Customize

- Update the introduction, skills, sample project cards, and experience/education placeholders in `index.html`. Replace sample content with verified details, or remove sections that do not apply.
- Add your preferred contact address to the `mailto:` link in the Contact section. Until then, it opens a blank email draft without inventing a recipient.
- Adjust colors, spacing, and responsive breakpoints in `styles.css`.
- Edit `script.js` to change the mobile navigation and reveal behavior.
- Keep the GitHub profile URL and page metadata current when personalizing the site.

## Deploy with GitHub Pages

1. Push this repository to GitHub.
2. Open the repository's **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Choose the branch containing the site and the `/ (root)` folder, then save.
5. Wait for the Pages deployment to finish; GitHub will show the published site URL in the Pages settings.

The site files are already at the repository root, so no build workflow or generated output folder is required. The repository README is kept as a brief profile README; this document contains website instructions.
