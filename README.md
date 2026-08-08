# InTune String Ensemble — website

Static site for [intunestrings.org](https://www.intunestrings.org). Plain HTML,
CSS, and about 30 lines of JavaScript. No build step, no frameworks, no
dependencies to keep updated.

```
.
├── index.html            Home
├── about.html            About / mission / history
├── organizations.html    Organizations we support
├── members.html          Member bios
├── contact-us.html       Contact info + form
├── 404.html              Not-found page
├── css/style.css         All styling
├── js/nav.js             Mobile menu toggle
├── images/               Photos and icons (see images/README-IMAGES.md)
├── favicon.ico           Bass clef icon, fallback for older browsers
├── CNAME                 Custom domain for GitHub Pages
├── .nojekyll             Tells Pages to serve files as-is
├── robots.txt
└── sitemap.xml
```

---

## Before you deploy: one thing to fill in

### Hook up the contact form

GitHub Pages serves static files only — it can't process a form submission. The
form is wired for [Formspree](https://formspree.io), whose free tier covers 50
submissions a month.

1. Sign up at formspree.io and create a new form.
2. Copy the endpoint it gives you — it looks like `https://formspree.io/f/abcdwxyz`.
3. In `contact-us.html`, find `YOUR_FORM_ID` and replace it with your 8-character ID.
4. Submit the form once yourself; Formspree emails you a confirmation link to
   activate delivery.

If you'd rather skip the form entirely, delete the `<form>` block — the email
address sits right beside it.

Formspree delivers to whatever address you register with, so sign up using
`intunestrings@gmail.com` (or forward to it).

---

## Deploying to GitHub Pages

### Publish the repo

1. On [github.com](https://github.com), click **+** → **New repository**. Name it
   `intune-website` (any name works) and make it **Public** — Pages requires
   public repos on the free plan.
2. Upload the files. Easiest path without the command line: on the empty repo
   page click **uploading an existing file**, then drag in everything from this
   folder.

   With git installed:

   ```bash
   cd path/to/this/folder
   git init
   git add .
   git commit -m "Initial site"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/intune-website.git
   git push -u origin main
   ```

   One catch with drag-and-drop: the browser uploader hides dotfiles, so
   `.nojekyll` won't come along. Add it afterward with **Add file → Create new
   file**, name it `.nojekyll`, leave it empty, and commit.

3. In the repo, go to **Settings → Pages**. Under *Build and deployment*, set
   **Source** to *Deploy from a branch*, branch **main**, folder **/ (root)**.
   Save.
4. Wait a minute or two, then visit `https://YOUR-USERNAME.github.io/intune-website/`.

### Point intunestrings.org at it

The `CNAME` file already contains `www.intunestrings.org`. You also need DNS
records, which live wherever the domain is registered. Squarespace may be both
your registrar and your host — check **Settings → Domains** in Squarespace to
see which.

At your DNS provider, create:

| Type | Host | Value |
|---|---|---|
| CNAME | `www` | `YOUR-USERNAME.github.io` |
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |

The four A records point the bare domain (`intunestrings.org`, no `www`) at
GitHub's servers so it redirects to the `www` version. Delete any old
Squarespace A or CNAME records for the same hosts, or they'll conflict.

Then in **Settings → Pages**, enter `www.intunestrings.org` under *Custom
domain* and check **Enforce HTTPS** once the certificate finishes provisioning
(usually under an hour, occasionally up to 24).

⚠️ **Keep Squarespace active until the new site is live and the domain
resolves.** If Squarespace is your registrar, cancel the *website* plan but keep
the *domain* registration, or transfer the domain to a registrar like Cloudflare
or Namecheap first. Letting the registration lapse means losing the domain.

---

## Editing the site

Open any `.html` file in a text editor. The pages are hand-written and readable —
to change a member bio, find the name and edit the paragraph next to it.

**Colors and fonts** are all defined at the top of `css/style.css`:

```css
:root {
  --ink:    #1c1c1c;   /* body text */
  --accent: #6b7f6e;   /* links, button hover — muted sage */
  --paper:  #ffffff;
  ...
}
```

Change a value there and it updates everywhere.

**The navigation menu** is repeated in each HTML file's `<header>`. Adding a page
means adding a `<li>` to all five (plus `404.html`). Slightly tedious, but it
keeps the site dependency-free.

**Previewing locally** — double-clicking `index.html` works for most things, but
some browsers restrict fonts and scripts over `file://`. For a proper preview:

```bash
cd path/to/this/folder
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

---

## Notes

- No cookies, no analytics, no trackers. Add Plausible or Google Analytics later
  if you want visitor stats.
- The site uses one typeface throughout: Montserrat, loaded from Google Fonts in
  weights 400/500/600/700. To change it, edit `--font-sans` in `css/style.css`
  and update the `<link>` tag in each HTML file's `<head>`. To drop the external
  request entirely, download the `.woff2` files into a `fonts/` folder and swap
  the `<link>` tags for an `@font-face` block.
- Layout, styles, and markup here are original — nothing was copied from the
  Squarespace template.
