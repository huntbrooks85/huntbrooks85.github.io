# Hunter Brooks — GitHub Pages website

This folder contains a static HTML/CSS recreation of the main content visible on the Wix homepage.

## Before publishing

1. The page currently references the two images and CV hosted by your existing Wix site so the first preview resembles the current site.
2. For a fully independent move (before cancelling Wix), download those two image files and the CV from Wix and save them in `images/` and `documents/`; then change the image and CV links in `index.html` to the local paths (`images/profile.jpg`, `images/research.jpg`, and `documents/Hunter_Brooks_CV.pdf`).
3. Check the biography and update the Ph.D. year/status if it has changed.
4. Open `index.html` in a browser to preview the site locally.

The site uses relative links, so it can be published at the root of a GitHub Pages repository named `YOUR-USERNAME.github.io`.

## Publish with GitHub Pages

1. Create a public GitHub repository named exactly `YOUR-USERNAME.github.io` (replace with your GitHub username).
2. Upload the contents of this folder to the repository root. Do not upload the outer `hunterbrooks_github_pages` folder itself.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose branch `main` and folder `/ (root)`, then save.
6. Wait for the Pages deployment to finish. Your site will be at `https://YOUR-USERNAME.github.io`.

## Files

- `index.html` — homepage content and navigation
- `css/style.css` — layout, colors, typography, and mobile styling
- `images/` — images used by the page
- `documents/` — CV PDF
