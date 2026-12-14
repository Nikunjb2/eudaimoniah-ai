# Eudaimoniah AI website

A small static site (plain HTML + CSS, no build step) for GitHub Pages.

```
index.html                         Landing page
blog/index.html                    Blog list
blog/why-we-are-building-eudaimoniah.html   First post
blog/_post-template.html           Copy this to write a new post (not published)
assets/style.css                   All styles (brand colours at the top)
assets/emblem.svg                  Logo mark, also the favicon
assets/og.png                      Preview image shown when the link is shared
```

To preview it, double-click `index.html` to open it in your browser.

## Put it online with GitHub Pages (about 10 minutes)

1. Sign in at https://github.com and click **New repository**.
   - Name it `eudaimoniah-ai`. Your site will be at `https://nikunjb2.github.io/eudaimoniah-ai/`.
   - Set it to **Public** (GitHub Pages is free only for public repositories).
   - Click **Create repository**.
2. On the new repo page, click **uploading an existing file**. Drag in **everything inside this
   folder** (`index.html`, `README.md`, and the `assets` and `blog` folders), then click **Commit changes**.
3. Go to **Settings → Pages**. Under *Build and deployment*, set **Source: Deploy from a branch**,
   **Branch: main**, folder **/ (root)**, and click **Save**.
4. Wait 1–2 minutes and refresh the page. GitHub shows **"Your site is live at …"**. Put that link in your YC application.

### Optional, after it is live
- **Link previews** already point to `https://nikunjb2.github.io/eudaimoniah-ai/assets/og.png`.
  If you name the repo something other than `eudaimoniah-ai`, search for that URL and update it.
- **Your own domain** (e.g. `eudaimoniah.ai`): buy it from any registrar, then add it in
  **Settings → Pages → Custom domain** and follow GitHub's DNS instructions.

## Write a new blog post

1. Copy `blog/_post-template.html` and rename it, e.g. `blog/our-first-user-test.html`
   (lowercase, hyphens, no spaces).
2. Replace everything in CAPITALS and write the post inside `<div class="prose"> … </div>`.
   Each paragraph is `<p>…</p>` and each heading is `<h2>…</h2>`.
3. Open `blog/index.html`, copy one `<a class="post-item">…</a>` block, paste it **at the top**
   of the list, and change the link, date, title and summary.
4. Upload the changed files to GitHub (**Add file → Upload files**). The site updates in about a minute.

## Things to update
- Team: add LinkedIn / GitHub links and photos in the Team section of `index.html`.
- Email: every contact link points to the founder's Gmail. Search and replace it if you set up a company address.
