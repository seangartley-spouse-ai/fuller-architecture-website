# Fuller Architecture Website — How to Add a New Project

> **Current state (Dec 2026): single landing page — Home, About, Clients, Contact.**
> The Portfolio and In the News sections are parked.
> Their data files (`data/projects.js`, `data/news.js`), images and script code
> are all still here — see **Restoring the parked sections** below.

The website is fully data-driven: **every project on the site comes from one file,
[`data/projects.js`](data/projects.js)**. You never need to touch the HTML, CSS, or
JavaScript to add, edit, or remove a project.

## Adding a new project (2 steps)

### Step 1 — Add the photos

1. Create a new folder inside `images/` named after the project.
   Use lowercase letters/numbers, no spaces — e.g. `images/smithchapel/`
2. Copy the project photos into that folder. Any JPG file names work
   (e.g. `photo1.jpg`, `exterior.jpg`), but keeping a simple numbered
   pattern like `main1.jpg`, `main2.jpg`, ... is easiest.

**Photo tips**
- The first image in the list is used as the card thumbnail on the portfolio grid.
- Landscape (wider than tall) photos look best.
- Recommended size: at least **1200px wide** for crisp display on modern screens.
  (The photos migrated from the old site are only ~600px wide — replacing them
  with high-resolution originals over time will noticeably sharpen the site.)

### Step 2 — Add an entry to `data/projects.js`

Open `data/projects.js` in any text editor (Notepad works). Copy an existing
block and edit it. A project entry looks like this:

```js
{
  "slug": "smithchapel",
  "title": "Smith Chapel United Methodist Church",
  "location": "Mocksville, North Carolina",
  "category": "Religious",
  "featured": false,
  "description": "A one-paragraph description of the project...",
  "folder": "smithchapel",
  "images": ["main1.jpg", "main2.jpg", "main3.jpg"]
},
```

Field by field:

| Field | What it does |
|---|---|
| `slug` | Unique short id, lowercase, no spaces. Not shown to visitors. |
| `title` | Project name shown on the card and detail view. |
| `location` | City/state line shown under the title. Can be `""` if unknown. |
| `category` | One of: `Religious`, `Financial`, `Civic`, `Education`, `Commercial`, `Planning`. Controls which filter button shows it. |
| `featured` | `true` sorts it toward the front of its category. |
| `description` | The paragraph shown in the project pop-up. |
| `folder` | The folder name you created inside `images/`. |
| `images` | The photo file names inside that folder, in display order. The **first** one is the thumbnail. |

**Watch the commas:** every project block ends with `},` except the very last
one in the list, which ends with `}` (no comma).

### That's it
Save the file, refresh the site, and the new project appears in the grid
with its filter, pop-up gallery, and thumbnails — automatically.

## Editing or removing a project

- **Edit**: change the text in that project's block in `data/projects.js`.
- **Remove**: delete the project's block (and optionally its image folder).
- **Reorder photos**: reorder the file names in the `images` list.

## Adding a new category

Categories are created automatically from the data. To add e.g. `Residential`,
just use `"category": "Residential"` on a project — then add the word
`"Residential"` to the `CATEGORY_ORDER` list at the top of `js/main.js` so it
gets a filter button in the right position.

## Changing the hero (top-of-page) slideshow

The rotating full-screen photos are listed at the top of `js/main.js`
(`HERO_IMAGES`). The rotation shows **one photo per project**, the sharpest,
best view of each (mostly exteriors), ordered so building types alternate.
Each line has a comment naming the project. Only the current and next photo
are downloaded at any moment, so a long list doesn't slow the page down.

- **Swap a project's photo**: change the file name on that project's line,
  e.g. `images/featured/sage-pet/image-01.jpg` → `image-03.jpg`.
- **Add a new project**: copy its best photo into `images/hero/` (create the
  folder the first time; lowercase name, no spaces, e.g.
  `images/hero/smith-chapel.jpg`) and add the path to the list. Order in the
  list = order on screen.
- **Remove one**: delete its line.

Landscape photos, **1920px wide or more**, look best since they fill the screen.
Yadkinville UMC is left out for now because its photos are only 424px wide.
Add it back once a larger photo is available.
(The older `images/rotator/` files are not currently used.)

## Restoring the parked sections

The Portfolio and In the News sections were removed from `index.html`
in December 2026 but nothing else was deleted. To bring one back, copy its
`<section>` block from the previous version of `index.html` in the GitHub
history, re-add its link to the header and footer navigation, and (for
Portfolio and News) re-add these lines just above `<script src="js/main.js">`:

```html
<script src="data/projects.js"></script>   <!-- Portfolio (also needs the project modal markup) -->
<script src="data/news.js"></script>       <!-- In the News -->
```

The script code for both is still in `js/main.js` and switches on automatically
once the section and its data file are back on the page.

## Adding an "In the News" article

News articles work the same way as projects: they all live in
[`data/news.js`](data/news.js). Copy an existing block and edit it — newest
articles go at the top of the list. Each entry has:

| Field | What it does |
|---|---|
| `source` | The publication name (e.g. "Davie County Enterprise Record"). |
| `date` | Shown next to the source (e.g. "March 2026"). |
| `title` | The article headline. |
| `quote` | A short pull-quote shown in italics. Can be `""` to omit. |
| `summary` | One or two sentences about the article. |
| `url` | Link to the full article. |

## Other content

- **Contact info / address / phone**: edit the Contact and footer sections of `index.html`.
- **About text**: edit the About section of `index.html`.
- **Team photos**: `images/team/`, one square JPG per person, about 800×800px,
  cut from the full-size headshot (not from a proposal PDF, where photos are
  shrunk). Plain square corners: the site rounds them automatically.
- **Colors and fonts**: edit the `:root` variables at the top of `css/style.css`.

## Notes for the developer / host

- The site is 100% static (HTML/CSS/JS) — host it anywhere (Netlify, Vercel,
  GitHub Pages, or any web host). No PHP or database required.
- Hosting: GoDaddy Web Hosting (Economy, Apache/cPanel) — see
  `DEPLOY-TO-GODADDY.md` for the step-by-step upload and SSL instructions.
- The old site's SSL certificate has **expired** — install the GoDaddy SSL
  certificate (or cPanel AutoSSL) as part of the relaunch.
- **The contact form arms itself only on the real domain.** In `index.html`
  the form ships disarmed (`action="#"`, `data-disabled="true"`), so the
  GitHub preview or a local copy never sends email. When the page is served
  from `fullerarchitecture.com` (or `www.`), `js/main.js` switches the form to
  `https://formsubmit.co/kevin@fullerarchitecture.com` automatically.

### Launch checklist (do these at domain cutover)

1. Upload the site and confirm https://fullerarchitecture.com loads with the
   padlock (see `DEPLOY-TO-GODADDY.md`).
2. Submit one test message through the form. FormSubmit.co then sends a
   **one-time activation email to kevin@fullerarchitecture.com** — have Kevin
   click the link, and confirm the test message arrives after that.
3. Form details: no account needed; spam protection is a hidden honeypot
   field (`_honey`); FormSubmit's captcha is disabled for a friction-free
   form — a reasonable tradeoff for a site of this size.
- Text placed in `data/projects.js` / `data/news.js` is rendered as plain
  text (HTML in those fields is escaped, and news links must be http/https).
