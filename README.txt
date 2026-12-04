KING DULA 2M OFFICIAL WEBSITE - Setup guide
=========================================
Static personal site: 7 categories, search, downloadable files, posts, four local tools, and an owner publishing panel. No server or paid plan is required for ordinary GitHub Pages use. No live AI chatbot is included.

1. FREE HOSTING (phone or computer)
- Sign in at https://github.com/ and create a PUBLIC repository named YOUR-GITHUB-USERNAME.github.io (replace YOUR-GITHUB-USERNAME with your actual username). A different repository name works too, with a project URL.
- Extract this ZIP. Upload the CONTENTS of the extracted folder to the repository root (index.html, style.css, app.js, admin.html, admin.js, catalog.json, archive.html, robots.txt, .nojekyll, and assets/). Keep the assets folder and its filenames intact. If mobile browser upload does not preserve folders, use GitHub web UI to create the assets folder (create assets/placeholder.txt), then open that folder and upload banner.webp and favicon.png (icon.svg is retained as an optional legacy asset) there. The .nojekyll file may be hidden on your phone; it is optional for these plain static files.
- Commit to main. In repository Settings > Pages > Source choose Deploy from a branch, then main and /(root), Save. Wait for the deployment to finish; Pages displays your actual URL.
- Example: https://YOUR-GITHUB-USERNAME.github.io/ (not an existing site until deployed).
- Do not upload private data, passwords, credentials or files you lack the right to distribute. Free public GitHub repositories and Pages are PUBLIC. GitHub Pages is intended for personal/project sites, not a commercial SaaS, store or bulk file distribution service. Current limits: https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits

2. OWNER UPLOAD PANEL
- On your own published website, click Admin. The page is public but only a GitHub credential authorized for the repository can write. Never paste a token into another person's site.
- Open https://github.com/settings/personal-access-tokens/new and create a FINE-GRAINED token. Choose a short expiry (e.g. 30 days), your own resource owner, Only select repositories, select only this website repository, Repository permissions > Contents > Read and write. Do not grant unnecessary permissions. Metadata read permission is automatically included. Do not use your GitHub password or a broad/classic token.
- In your own Admin panel enter your GitHub username, repo name, branch main, actual public site URL including any project subpath, and the token privately. Click Connect GitHub. Token stays in page memory, is not saved in site files or browser storage, and is only sent to api.github.com. Disconnect when finished and revoke tokens if exposed. Do not share screenshots showing the token.
- Enter a title, category, description, choose a file (optional), or add an HTTPS link (optional). A post without a file or link is also supported. Confirm rights/public disclosure. Press Publish post. Pages may take several minutes to reflect the new commit.
- Maximum attachment size in this panel: 10 MiB. For larger files, use a permitted external storage or GitHub Release download link, subject to the provider's limits. No HTML, JavaScript or SVG uploads through this panel. Uploaded files are not scanned by this site. Do not publish unsafe software, unauthorized APKs or secret VPN credentials.
- Edit from the existing-post dropdown, or Unpublish. Unpublishing removes the current post/file from the site but copies may remain in public Git history, search caches, or other users' downloads.
- This panel commits a static post page, attachment, catalog.json, archive.html, sitemap.xml, and robots.txt in a single Git commit. Multiple editors may conflict; reconnect and retry. A real GitHub connection and Pages deployment are required.

3. GOOGLE SEARCH
- After deploying, connect in Admin and press Create / refresh sitemap only (or publish your first post). This creates sitemap.xml with your real HTTPS site URL and a crawlable static archive. The home page already has a title, meta description and crawlable content. Each published post has its own URL, description and canonical link.
- Open https://search.google.com/search-console and add a URL prefix property using the actual site URL. Use the HTML file verification method: upload the exact verification HTML file Google provides to the repository root through GitHub's own UI, wait for Pages deployment, then click Verify in Google Search Console. Keep the file there. Submit sitemap.xml in Sitemaps, use URL Inspection on your homepage, and Request indexing.
- Google indexing can take days or weeks; search appearance/ranking is never guaranteed. Add useful, original posts. https://developers.google.com/search/docs/crawling-indexing/ask-google-to-recrawl

4. LOCAL PREVIEW
- Open the extracted folder with a local web server (for example python -m http.server 8000), then visit http://localhost:8000. Opening index.html as a raw file may block catalog fetches. Local preview does not publish anything.
- AI section contains a local prompt builder and link to ChatGPT, not a server-based AI chatbot.

PHOTO LOGO AND GOOGLE SEARCH
The square favicon is a crop of the supplied KING DULA 2M banner. For Google Search favicon eligibility, publish the homepage at the root of the hostname (e.g. YOUR-GITHUB-USERNAME.github.io), rather than only at a project subdirectory. Google must crawl the homepage and favicon; display is not guaranteed.


OFFICIAL SOCIAL LINKS (V7)
YouTube and WhatsApp contact buttons are on the homepage and footer. The WhatsApp link contains your publicly visible contact number and a prefilled greeting; it opens a chat but does not send a message automatically.
