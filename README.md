# ariannadaniel.com

Personal site. Plain HTML and CSS, no build step, no dependencies. Edit a file,
commit, and GitHub Pages publishes it in about a minute.

## Files

```
index.html              the whole main page (hero, about, photos, research, publications, skills, contact)
assets/style.css        all styling. Colors and fonts are variables at the top.
images/                 photos. Replace the placeholders with your own.
files/                  put your CV PDF here
notes/index.html        the blog index
notes/post-template.html  copy this to start a new post
```

## Turning it on

1. Push this repo to GitHub.
2. In the repo, go to **Settings → Pages**.
3. Under *Build and deployment*, set Source to **Deploy from a branch**,
   branch `main`, folder `/ (root)`. Save.
4. A minute later the site is live at `https://addaniel-16.github.io/personal_website/`

## Getting your name in the URL

Buy `ariannadaniel.com` (or `.org`, `.science`) from Namecheap, Cloudflare or
Google Domains, about $12/year. Then:

1. Create a file in this repo called `CNAME` containing one line:
   `ariannadaniel.com`
2. At your domain registrar, add these DNS records:

   | Type  | Name | Value |
   |-------|------|-------|
   | A     | @    | 185.199.108.153 |
   | A     | @    | 185.199.109.153 |
   | A     | @    | 185.199.110.153 |
   | A     | @    | 185.199.111.153 |
   | CNAME | www  | addaniel-16.github.io |

3. In **Settings → Pages**, enter the domain in *Custom domain* and tick
   *Enforce HTTPS*.

Everything on the site uses relative links, so nothing breaks when the domain changes.

## Adding a photo

1. Put the image file in `images/`. Name it something simple, no spaces.
2. In `index.html`, find the comment `TO ADD A PHOTO`.
3. Copy one of the `<figure class="shot">` blocks, paste it below, and change the
   `src` and the caption.

To replace an existing placeholder, just save your photo over
`images/photo-1.jpg` with the same filename. Nothing else to edit.

Photos look best at roughly 1200px wide. Anything much larger makes the page slow,
so resize before uploading.

## Adding a project

In `index.html`, find the comment `TO ADD A PROJECT`. Copy a whole
`<article class="project">` block and edit it. The pieces:

- `<p class="meta">` the small grey label above the title
- `<h3>` the project title
- `<div class="results">` the big numbers. Copy or delete `<div class="result">` blocks as needed.
- `<ul class="tags">` tool names. One `<li>` each.
- `<div class="actions">` links out to code, papers, slides.

## Adding a publication

In `index.html`, find the comment `TO ADD AN ENTRY`. Copy an `<li>` and edit.
Keep your own name wrapped in `<span class="me">` so it stays bold.

## Adding a blog post

1. Copy `notes/post-template.html` to `notes/your-post-name.html`
2. Write the post inside the `<article class="post">` block.
3. In `notes/index.html`, copy an `<li>` in the list and point it at your new file.

## The palette

| Name | Hex | Where it is used |
|------|-----|------------------|
| Champagne | `#F2DEC1` | the page background |
| Burnt orange | `#C65D28` | rules, the left edge of project cards, funnel bars |
| Garnet | `#862D42` | links, section accents, the contact panel |
| Golden amber | `#D5A037` | tag tints and the widest funnel bar |

Two of these cannot carry body text at a readable contrast on a pale
background: golden amber fails outright, and burnt orange only passes for
large text. So amber and orange are used as fills, lines and shapes, while
garnet does the work wherever a colour has to be read as words. Text itself
is `#2A1016`, a near-black pulled toward garnet so it sits in the same family
rather than looking like borrowed grey.

## Changing colors or fonts

Open `assets/style.css`. The first block defines everything:

```css
--champagne: #F2DEC1;   /* page background */
--garnet:    #862D42;   /* links, contact panel */
--orange:    #C65D28;   /* rules and bars */
--amber:     #D5A037;   /* tints */
--ink:       #2A1016;   /* text */
```

Change a value there and it updates everywhere on the site. If you swap a
colour, check it against the background at
[webaim.org/resources/contrastchecker](https://webaim.org/resources/contrastchecker/).
Body text wants 4.5:1 or better.

## Before you share the link

Search the files for `TODO` and fill those in:

- the exact citation and DOI for the 2025 *Journal of Fungi* review
- Google Scholar and ORCID links in the footer
- your CV as `files/arianna-daniel-cv.pdf`
- replace the placeholder images

## Previewing locally

```bash
cd personal_website
python3 -m http.server 8000
```

Then open http://localhost:8000
