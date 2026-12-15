# Satguru Interiors & Decor – Website

Static website (plain HTML/CSS/JS, no build step) for Satguru Interiors & Decor – painting and interior solutions across Nashik, Mumbai, Gujarat and Pune.

## Structure

```
index.html        # Home            -> /
about/index.html  # About           -> /about/
services/index.html  # Services     -> /services/
contact/index.html   # Contact      -> /contact/
images/           # photos used by the site
sitemap.xml       # list of pages for Google
robots.txt        # tells Google it may crawl, and where the sitemap is
favicon.svg
netlify.toml      # Netlify settings
vercel.json       # Vercel settings
robots.txt
```

Each page is its own real web address, which is what Google needs to list them separately.

## Open it on your computer

Right-click the zip → **Extract All** first (opening `index.html` from inside the zip will NOT work), then double-click `index.html` in the extracted folder. The menu links and images work offline because all paths are relative.

## Upload to GitHub

1. Create a new repository on github.com (for example `satguru-interiors-decor`). Leave "Add a README" unticked.
2. On the empty repo page click **uploading an existing file**, drag in everything from this folder (including the `images` folder), then **Commit changes**.
   Or from a terminal inside this folder:
   ```bash
   git init
   git add .
   git commit -m "Initial website"
   git branch -M main
   git remote add origin https://github.com/<your-username>/satguru-interiors-decor.git
   git push -u origin main
   ```

## Connect GitHub to each host

Use these settings on every host: **Branch** `main`, **Build command** empty, **Output / publish directory** `.` (the repo root).

### Netlify
1. Add new site → **Import an existing project** → GitHub → choose the repo.
2. Leave the build command empty and publish directory as `.` (already set by `netlify.toml`). Deploy.
3. Every push to `main` redeploys automatically. Add your domain under **Domain management**.

### Vercel
1. Add New → **Project** → import the GitHub repo.
2. Framework Preset: **Other**. Leave Build Command empty and Output Directory `.`. Deploy.
3. Every push to `main` redeploys automatically. Add your domain under **Settings → Domains**.

### Hostinger
Hostinger shared and Business plans can pull from GitHub (hPanel → **Advanced → Git**):
1. Repository: `https://github.com/<your-username>/satguru-interiors-decor.git`, branch `main`, install path: leave empty for `public_html`.
2. For a private repo, add the SSH deploy key that hPanel shows under the repo's **Settings → Deploy keys** on GitHub.
3. Click **Create**, then **Deploy**. Turn on **Auto deployment** and copy the Webhook URL into the repo's **Settings → Webhooks** (content type `application/json`, "Just the push event") so each push updates the site.

If your Hostinger plan has no Git option, upload `index.html` and `images/` into `public_html` using File Manager instead.

## Editing

Change text directly in the page file (`index.html`, `about/index.html`, …). The header and footer repeat in all four files, so change them in each (search for the wording you want), commit, and the hosts redeploy. Replace any photo by uploading a new file with the same name into `images/`.

## Contact details used on the site

Phone / WhatsApp: +91 98234 43913 · Damodar Nagar, Pathardi Phata, Nashik, Maharashtra 422010


## Getting found on Google

If you change the website address (for example to a custom domain), replace `https://satguruinterior.vercel.app` in `sitemap.xml`, `robots.txt` and the `canonical` / `og:` tags in the four HTML files.

1. Open https://search.google.com/search-console and sign in with a Google account.
2. **Add property → URL prefix** → enter `https://satguruinterior.vercel.app/`.
3. Verify with the **HTML tag** method: copy the `<meta name="google-site-verification" ...>` line and paste it into the `<head>` of `index.html` where the comment says so. Commit, wait for the redeploy, then click **Verify**.
4. **Sitemaps** → enter `sitemap.xml` → Submit.
5. **URL inspection** → paste each of the four page addresses → **Request indexing**.
6. Indexing usually takes a few days to a few weeks. Check with a Google search for `site:satguruinterior.vercel.app`.

In Vercel, also check **Settings → Deployment Protection** is not blocking the production site.
