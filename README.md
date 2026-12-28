# WishWorld

A free, static greeting-card maker. No account, server, or database is required.

## Run locally
Open `index.html` in a modern browser.

## Publish for free
1. Create a GitHub account at https://github.com if you don't have one.
2. Create a public repository named `wishworld`.
3. Upload `index.html`.
4. Open repository **Settings → Pages**.
5. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish. Your site will be at `https://YOUR-USERNAME.github.io/wishworld/`.

Alternative: drag the folder into Netlify Drop at https://app.netlify.com/drop.

## How links work
Each greeting's data is encoded into the URL fragment (`#wish=...`). The browser does not send the fragment to the hosting server. The page reads it and renders the greeting. The greeting has no built-in expiry and no database is needed.

## Important limitations
- A greeting link works as long as the WishWorld site remains published at the same URL.
- Anyone who has the link can view and forward it.
- There is no central admin dashboard or visitor analytics in this static edition.
- There is no server-side storage, so the creator cannot retrieve a lost link unless they saved it.
- Very long messages create longer URLs. Keep messages reasonably short.
- To use a custom domain, register a domain separately; domains are generally not free.
