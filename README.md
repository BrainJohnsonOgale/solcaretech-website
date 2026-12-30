# SolcareTech website

A responsive static business website for SolcareTech.

## Preview locally
Open `index.html` in a browser.

## Publish with Cloudflare Pages
1. Create a GitHub repository (for example, `solcaretech-website`).
2. Upload `index.html`, `styles.css`, and `script.js` to the repository root.
3. In Cloudflare, open **Workers & Pages → Create → Pages → Connect to Git**.
4. Select your GitHub repository.
5. For a plain HTML site, leave the build command empty and set the build output directory to `/` (or the repository root, depending on the dashboard prompt).
6. Deploy. Cloudflare will provide a `*.pages.dev` address.
7. You can connect a custom domain later from the Pages project’s **Custom domains** settings.

## Important
The enquiry form uses `mailto:` to open the visitor's email application. It does not send or store form submissions on a server. Phone links are clickable. The phone numbers and email are taken from the supplied SolcareTech flyer.
