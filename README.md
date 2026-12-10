# Gaurang Sahane — Portfolio

Personal portfolio site, live at **https://gaurangsahane2050.vercel.app**.

Plain HTML, CSS and JavaScript with no framework and no build step.

```
index.html     all page content (hero, projects, experience, education, skills, about, contact)
styles.css     design tokens at the top, then sections in page order, then responsive rules
script.js      mobile menu, scroll reveal, active nav link, copy email/phone
assets/        photos (resized, EXIF/GPS stripped) and og.jpg social preview
vercel.json    clean URLs and cache headers
```

## Edit content

Everything visible is in `index.html`. To add a project, copy one `<article class="card-work">` block in the
**Selected Works** grid (or one `<li>` in **More work**) and change the text and link. Cover colours are
`.cover--1` … `.cover--6` in `styles.css`.

## Preview locally

```bash
python -m http.server 8000
# open http://localhost:8000
```

## Deploy

```bash
npx vercel --prod
```

The folder is linked to the Vercel project `gaurangsahane2050`. If the GitHub repo is connected in Vercel,
pushing to `main` deploys too.
