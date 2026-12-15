# Satguru Interiors & Decor – Website

Plain HTML website, **no folders and no build step**. Every file sits in one single level, so it can be uploaded to GitHub in one go.

## Files (all in the same folder)

- `index.html`, `about.html`, `services.html`, `contact.html` – the four pages
- `hero-*.jpg`, `about-team.jpg`, `project-*.jpg` – pictures
- `sitemap.xml`, `robots.txt`, `favicon.svg` – for Google
- `vercel.json`, `netlify.toml` – host settings (optional, already set)

## Open it on your computer

Right-click the zip → **Extract All**, then double-click `index.html`.

## Upload to GitHub (easy way)

1. Extract the zip.
2. On github.com open your repository → **Add file → Upload files**.
3. Open the extracted folder, press **Ctrl+A** to select all files, and drag them onto the GitHub page (or use "choose your files" and select all). There are no folders to worry about.
4. Delete the old `about`, `services`, `contact` and `images` folders from the repository if they exist (open the folder → "..." menu → Delete directory), then **Commit changes**.

**GitHub Desktop:** copy all the extracted files into your local repository folder (replace the old ones), then in GitHub Desktop write a summary, click **Commit to main**, then **Push origin**.

## Connect to a host (same on all)

Branch `main`, build command empty, output directory `.` (repo root).

- **Netlify:** Add new site → Import from GitHub → pick the repo → Deploy.
- **Vercel:** Add New → Project → import the repo → Framework "Other" → Deploy.
- **Hostinger:** hPanel → Advanced → Git → repository URL, branch `main`, leave install path empty → Create → Deploy (turn on auto deployment). Or upload all files into `public_html` with File Manager.

## Getting found on Google

If you use a different web address, replace `https://satguru-interiors-decor-v1.vercel.app` in `sitemap.xml`, `robots.txt` and the `canonical` / `og:` lines in the four HTML files.

1. https://search.google.com/search-console → Add property → URL prefix → your address.
2. Verify with the HTML tag: paste Google's `<meta name="google-site-verification" ...>` line into `index.html` where the comment says, redeploy, click Verify.
3. Sitemaps → submit `sitemap.xml`. URL inspection → Request indexing for each page.
4. In Vercel, check Settings → Deployment Protection is not blocking the live site.

Contact on the site: +91 98234 43913 · Damodar Nagar, Pathardi Phata, Nashik, Maharashtra 422010
