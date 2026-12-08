# Hunter Brooks — GitHub Pages website

This is a single-page academic/research portfolio inspired by the visual structure of Jackie Faherty's site, with Hunter Brooks' information and the Pleiades image from the current Wix homepage.

## Preview locally

Open `index.html` in a web browser.

## Publish

1. Create a **public** GitHub repository named `YOUR-GITHUB-USERNAME.github.io`.
2. Upload the contents of this folder to the repository root (not the containing folder).
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. After deployment, visit `https://YOUR-GITHUB-USERNAME.github.io`.

## Images and CV

The Pleiades hero image, profile image, and CV currently load from your existing Wix-hosted assets. This lets the page use the same Pleiades image already on your Wix site without changing the image.

For a completely independent move away from Wix, download those assets and place them in this repository:
- `images/pleiades.jpg`
- `images/profile.jpg`
- `documents/Hunter_Brooks_CV.pdf`

Then update the URLs in `index.html` and `css/style.css` to use those local files. In `css/style.css`, replace the remote image URL in `.hero-image` with `url('../images/pleiades.jpg')`.

## Customize

- Main content and navigation: `index.html`
- Colors, spacing, typography, and responsive layout: `css/style.css`
- The research section currently summarizes wide-wavelength spectroscopy, bolometric luminosities, and the L/T transition.
