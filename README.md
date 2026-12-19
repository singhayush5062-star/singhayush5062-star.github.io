# Ayush Singh — portfolio site

A plain HTML/CSS/JS site. No build step, no framework. Open `index.html` in a browser to see it.

```
index.html              the page
assets/css/style.css    all styling (colours are at the top, in :root)
assets/js/main.js       menu and scroll reveal
assets/media/           put photos or a video here later if you want them
assets/favicon.svg      tab icon
.nojekyll               tells GitHub Pages to serve files as they are
CNAME.example           rename to CNAME when you add a custom domain
```

## Before you put it online

1. **Photos (optional, later):** each project card shows a drawing for now. To use a photo, put it in `assets/media/` and replace that card's `<div class="art ...">…</div>` with
   `<img src="assets/media/your-photo.jpg" alt="What the photo shows" style="aspect-ratio:4/3;object-fit:cover;width:100%">`.
   Keep photos under about 400 KB (1600 px wide JPG is plenty).
2. Email, GitHub and LinkedIn are already set in the contact section of `index.html`.

## Put it on GitHub Pages (free)

1. Sign in to GitHub and create a new **public** repository named exactly `<your-username>.github.io`.
2. Upload everything in this folder to it (drag and drop on the repo page works, or use git):
   ```
   git init
   git add .
   git commit -m "Portfolio site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-username>.github.io.git
   git push -u origin main
   ```
3. In the repo go to **Settings → Pages**, set **Source: Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. After a minute or two the site is live at `https://<your-username>.github.io`.

## Point a custom domain at it

Works the same for a free student domain (.me from Namecheap, .tech, or .dev/.app from Name.com via the GitHub Student Developer Pack) or any domain you buy.

1. Rename `CNAME.example` to `CNAME` and put your domain inside it on one line, e.g. `ayushsingh.me` (no https, no slash). Commit and push.
2. In your domain registrar's DNS settings, add:
   - Four **A** records for the bare domain (`@`):
     `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - One **CNAME** record for `www` pointing to `<your-username>.github.io`
3. In the repo's **Settings → Pages**, type the domain in **Custom domain** and save. Once the certificate is ready, tick **Enforce HTTPS**.
4. DNS can take from a few minutes up to a day to update.

Tip: `.dev` and `.app` domains only work over HTTPS, which GitHub Pages provides once the certificate is issued.

## Changing the look

All colours are CSS variables at the top of `assets/css/style.css`. Change `--accent` to switch the orange for another colour. If you pick a light accent, also change `--accent-ink` to a darker shade of it so small text stays readable.
