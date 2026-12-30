# Portfolio — Mustapha Agboola

Static single-page portfolio. No build step, no dependencies, no framework.

```
index.html    markup
styles.css    design tokens + all styling
script.js     copy-to-clipboard buttons
me.jpg        hero portrait (500×625)
```

Only two things load from the network: the Google Fonts stylesheet (Archivo, IBM Plex
Sans, IBM Plex Mono) and nothing else. Everything is served from this folder.

## Run locally

```bash
python3 -m http.server 8000
# http://localhost:8000
```

Open `index.html` directly if you prefer — it works from `file://` too.

## Deploy

**GitHub Pages**

```bash
git init
git add .
git commit -m "Portfolio site"
git branch -M main
git remote add origin git@github.com:MustaphaAgboola/MustaphaAgboola.github.io.git
git push -u origin main
```

A repo named `MustaphaAgboola.github.io` serves at `https://mustaphaagboola.github.io`.
Any other repo name: Settings → Pages → Source: `main` / root.

**Netlify / Vercel** — drag the folder onto the dashboard, or:

```bash
npx netlify-cli deploy --prod --dir .
npx vercel --prod
```

**S3 + CloudFront**

```bash
aws s3 sync . s3://YOUR-BUCKET --exclude "README.md" --exclude ".git/*"
aws s3 website s3://YOUR-BUCKET --index-document index.html
```

## Editing

**Colours** — `styles.css` opens with a `:root` block holding every colour as a token.
Two blocks below it redefine the same token names for dark mode: one under
`prefers-color-scheme: dark` for viewers on system default, one under
`[data-theme="dark"]`. Change a colour in all three or it will only apply in one theme.

**Fonts** — three tokens in the same `:root` block: `--display` (Archivo, headings),
`--body` (IBM Plex Sans), `--mono` (IBM Plex Mono, labels and tags). Swapping a face
means editing the token *and* the Google Fonts URL in `index.html`.

**Content** — plain HTML sections in `index.html`: `#about`, `#skills`, `#experience`,
`#projects`, `#credentials`, `#contact`.

Adding a project: copy an `<article class="card">` block inside `#projects` and change
the heading, the paragraph, the `.tag` spans and the `.card-links` anchor. The first
card carries `lead-card`, which makes it span the full grid width — keep that on one
card only.

Adding a job: copy an `<article class="job">` block inside the timeline. Order is
newest first; the vertical rule and node markers are drawn in CSS, nothing to add.

**Photo** — replace `me.jpg`. Anything roughly 4:5 works; the CSS crops with
`object-fit: cover`. Keep it around 500px wide so the page stays light.
