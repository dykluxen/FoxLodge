# Fox Lodge — Fox Education Website

A modern, responsive educational website about foxes. Built as a static site, ready to deploy on **GitHub Pages** (no build step, no dependencies).

## Sections
- **Home** — hero + quick facts
- **About Foxes** — what makes a fox a fox, biology, senses
- **Types of Foxes** — cards for 12 species with quick facts
- **History of Foxes** — timeline from evolution to modern day
- **Other** — conservation status, fun facts, FAQ, myth-busting

## Project structure
```

.
├── index.html
├── css/style.css
├── js/main.js
├── pages/
│   ├── about.html
│   ├── types.html
│   ├── history.html
│   └── other.html
└── README.md

```

## Deploy to GitHub Pages (5 minutes)
1. Create a new GitHub repository (e.g. `fox-education`).
2. Upload all files, keeping the folder structure above. You can drag-and-drop in the GitHub web UI.
3. Go to **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Set **Branch** to `main` and folder to `/ (root)`. Click **Save**.
6. Wait ~1 minute. Your site is live at `https://<your-username>.github.io/fox-education/`.

### Using a custom domain (foxlodge.org)
1. In **Settings → Pages → Custom domain**, enter `foxlodge.org` and save.
2. At your DNS provider, add:
   - `A` records for `@` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `CNAME` record for `www` → `<your-username>.github.io`
3. Tick **Enforce HTTPS** once the certificate is issued.

## Editing content
- Text lives directly in the HTML files under each section.
- Colors, fonts and spacing are controlled by CSS variables at the top of `css/style.css`.
- Add a fox species by copying a `<article class="card">` block in `pages/types.html`.

## License
Content: CC BY-SA 4.0. Code: MIT.
