# Operating Systems Final Study Hub

This is a static, single-page study site prepared for GitHub Pages. The app, styles, and study content are bundled in `index.html`; no build command or server is required. It loads the Cairo web font from Google Fonts and falls back to local fonts if that request is unavailable.

## Publish on GitHub Pages

1. Extract this ZIP on your computer.
2. Create a GitHub repository for the site.
3. Upload the contents of this folder to the repository root. Keep `index.html` at the top level; do not upload the ZIP as a file and expect it to deploy.
4. Commit the files to the repository's `main` branch.
5. Open the repository's **Settings -> Pages**.
6. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose `main` and `/(root)`, then save.
7. Wait for the Pages deployment to finish. GitHub will show the published site URL in the Pages settings.

GitHub Pages looks for an entry file such as `index.html` in the selected publishing source. The empty `.nojekyll` file keeps this static bundle from being processed by Jekyll. See [GitHub's publishing-source guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Before publishing

Pages sites are publicly available on the internet, including when the source repository is private on plans that support private Pages sites. Review the page and repository contents before publishing. See [GitHub's Pages documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).
