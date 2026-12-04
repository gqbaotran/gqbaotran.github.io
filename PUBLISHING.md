# Publishing www.tran-gia-quoc-bao.com on GitHub Pages

The files in this folder are the complete website. Upload them as they are; do not rename anything.

| File | What it is |
|---|---|
| `index.html` | Homepage (served at `/`) |
| `about-me.html` | About me (served at `/about-me`, same address as on Google Sites) |
| `publications.html` | Research & publications (served at `/publications`, same address as on Google Sites) |
| `homepage.html` | Sends the old Google Sites address `/homepage` to `/` |
| `404.html` | Page shown for unknown addresses |
| `fonts/` | Latin Modern (LaTeX) fonts |
| `photo.jpg`, `photo-square.jpg`, `favicon.svg` | Portrait, link-preview image, tab icon |
| `sitemap.xml`, `robots.txt` | For search engines |
| `CNAME` | Tells GitHub the site's domain: `www.tran-gia-quoc-bao.com` |
| `.nojekyll` | Tells GitHub to serve the files as they are (it's a hidden file — keep it) |

## 1. Put the files on GitHub

1. Sign in at github.com (create a free account if needed).
2. Click **New repository**. Name it `<your-username>.github.io`, set it to **Public**, and create it.
3. In the new repository click **Add file → Upload files**, drag in everything in this folder (including the `fonts` folder and `.nojekyll`), then click **Commit changes**.
   - On a Mac, press Cmd+Shift+. in Finder to show hidden files such as `.nojekyll`.
4. Go to **Settings → Pages**. Under "Build and deployment", choose **Deploy from a branch**, branch **main**, folder **/(root)**, and **Save**.
5. Wait a minute, then open `https://<your-username>.github.io` — the site should appear.

## 2. Move the domain from Google Sites

Do this only after step 1 works.

1. **Free the domain in Google Sites:** open your site in Google Sites → **Settings** (gear) → **Custom domains** → remove `www.tran-gia-quoc-bao.com`. Keep the Google Site itself until the new site is live.
2. **Tell GitHub the domain:** repository **Settings → Pages → Custom domain** → enter `www.tran-gia-quoc-bao.com` → **Save**.
3. **Change the DNS records** where you bought the domain (Squarespace if it came from Google Domains, or GoDaddy, Namecheap, etc.):
   - Delete the old `www` CNAME record that points to `ghs.googlehosted.com`.
   - Add a **CNAME** record: host `www` → value `<your-username>.github.io`
   - Add four **A** records for the bare domain (host `@`):
     `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - Remove any other A/AAAA records on `@` that point elsewhere.
4. Wait for the change (usually minutes, up to 24–48 hours). In **Settings → Pages**, when the domain check is green, tick **Enforce HTTPS**.
5. Check: `https://www.tran-gia-quoc-bao.com`, `/about-me`, `/publications`, and `/homepage` (should jump to the homepage). `tran-gia-quoc-bao.com` without `www` should redirect too.

## 3. Get found by search engines

1. Go to **Google Search Console** (search.google.com/search-console), add the property `https://www.tran-gia-quoc-bao.com`, and verify it (the DNS TXT record option works with any registrar).
2. Under **Sitemaps**, submit `sitemap.xml`.
3. Under **URL inspection**, inspect `/`, `/publications`, `/about-me` and click **Request indexing** for each.
4. Optional: do the same in **Bing Webmaster Tools** (it can import from Search Console in one click).
5. Put the site address in your Google Scholar, ORCID, LinkedIn and GitHub profiles, and in your email signature. Links from those profiles are the strongest signal that the site is yours.
6. Test the link preview by pasting your address into a LinkedIn post draft (don't publish) or opengraph.xyz.

## 4. Updating later

Edit the files on GitHub (pencil icon) or upload new versions; the site updates in about a minute. If you change the design in Claude, ask for a fresh export and re-upload the three HTML files. After big changes, update the date in `sitemap.xml`.
