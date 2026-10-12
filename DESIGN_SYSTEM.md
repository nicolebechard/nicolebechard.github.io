# Design System: nicolebechard.com

This file defines what stays fixed across the portfolio site and what each page is free to change. It is written to stand alone, so it can be shared with a design tool or collaborator who has not seen the code.

The site is static HTML and CSS on GitHub Pages. Each page is a self-contained HTML file with its CSS in a `<style>` tag. No JavaScript, no build step.

---

## At a glance

The site has three kinds of pages. Each has a different level of freedom.

| Page type | Examples | Shared shell (nav, footer, fonts, neutrals) | Styling freedom |
|---|---|---|---|
| **Portfolio pages** | `index.html`, `contact.html`, work case studies | Yes, exactly | Accent color only |
| **Side Projects hub** | `side_projects.html` | Yes, exactly | Expressive: own accent palette, optional display font, custom components |
| **Side project pages** | `jobsearch/index.html` | No | Fully unique. Only requirement: a back-link to the hub |

```
                  ┌──────────────────────────────┐
                  │  SHARED SHELL                │
                  │  nav · footer · fonts ·      │
                  │  neutral palette             │
                  │                              │
                  │  Portfolio pages   Hub page  │
                  │  (uniform)         (expressive)
                  └──────────────┬───────────────┘
                                 │ hub cards link out
                ┌────────────────┼────────────────┐
                ▼                ▼                ▼
          Project page     Project page     Project page
          (own design)     (own design)     (own design)
          ← Side Projects  ← Side Projects  ← Side Projects
```

The idea: the hub is the frame that ties the side projects together. Each project page can look like its own thing, because the hub and the back-link carry the connection to the rest of the site. The contrast between a uniform work section and expressive side projects is intentional: shipped business work vs. experiments.

---

## The shared shell (portfolio pages and the hub)

Copy these blocks verbatim onto every portfolio page and the hub. Side project pages do not need them.

### Fonts

```html
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,600;1,400&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
```

- **Playfair Display:** headings and the wordmark
- **DM Sans:** body, default everywhere

The hub may load one extra display font for its content area. DM Sans stays the body font and Playfair stays the wordmark.

### Palette

```css
:root{
  /* LOCKED: brand neutrals, identical on every shell page */
  --ink:#1a1a2e;
  --slate:#4a4a6a;
  --mist:#f4f3f0;
  --cream:#faf9f7;
  --rule:#e0ddd8;

  /* THEMEABLE: set per page */
  --accent:#4f46e5;
  --accent-light:#c7d2fe;
  --accent-mid:#818cf8;
}
```

The nav's active-link underline uses `--accent`, so it picks up each page's color. That is the one place the shell flexes.

### Nav

**Current (live today):** About / Portfolio / Contact.

```html
<nav>
  <a href="index.html#about" class="name" style="text-decoration:none;">Nicole Bechard</a>
  <div class="links"><a href="index.html#about" style="text-decoration:none;color:inherit;">About</a><a href="index.html#work" style="text-decoration:none;color:inherit;" class="active">Portfolio</a><a href="contact.html" style="text-decoration:none;color:inherit;">Contact</a></div>
</nav>
```

**At hub launch:** About / Portfolio / Side Projects / Contact. Do not add the Side Projects link to live pages until the hub ships (see Hub launch checklist).

```html
<nav>
  <a href="index.html#about" class="name" style="text-decoration:none;">Nicole Bechard</a>
  <div class="links"><a href="index.html#about" style="text-decoration:none;color:inherit;">About</a><a href="index.html#work" style="text-decoration:none;color:inherit;">Portfolio</a><a href="side_projects.html" style="text-decoration:none;color:inherit;">Side Projects</a><a href="contact.html" style="text-decoration:none;color:inherit;">Contact</a></div>
</nav>
```

Put `class="active"` on the link for the current section: Portfolio on work case studies, Side Projects on the hub, Contact on the contact page.

**Planned:** a Writing link to Substack, added once the Substack is launched. Position to be decided then.

```css
nav{position:sticky;top:0;z-index:100;background:var(--cream);border-bottom:1px solid var(--rule);padding:1.2rem 4rem;display:flex;justify-content:space-between;align-items:center;}
nav .name{font-family:'Playfair Display',serif;font-size:1.1rem;color:var(--ink);}
nav .links{display:flex;gap:2.5rem;font-size:0.82rem;font-weight:500;letter-spacing:0.08em;text-transform:uppercase;color:var(--slate);}
nav .links a{text-decoration:none;color:inherit;}
nav .links a.active{color:var(--accent);border-bottom:1px solid var(--accent);padding-bottom:2px;}
@media (max-width:640px){nav{padding:1rem 1.5rem;}nav .links{gap:1.2rem;}}
```

> Four links plus the wordmark is tight at phone width. Check the 640px breakpoint when the Side Projects link is added.

### Footer

```html
<footer>
  <div>Nicole Bechard &nbsp;|&nbsp; Product Manager</div>
  <div class="footer-links">
    <a href="index.html#work">Portfolio</a>
    <a href="contact.html">Contact</a>
  </div>
</footer>
```

```css
footer{border-top:1px solid var(--rule);padding:1.8rem 4rem;display:flex;justify-content:space-between;align-items:center;font-size:0.77rem;color:var(--slate);font-weight:300;}
footer .footer-links{display:flex;gap:2rem;}
footer a{color:var(--slate);text-decoration:none;transition:color 0.2s;}
footer a:hover{color:var(--ink);}
@media (max-width:640px){footer{flex-direction:column;gap:1rem;text-align:center;padding:1.5rem;}footer .footer-links{gap:1.5rem;}}
```

---

## Portfolio pages (work case studies)

Unchanged from the original system. Work case studies use a locked, serious template. Only the accent color changes per company.

Every work case study opens with the same five header slots, in this order:

```
1. EYEBROW       Company + role + dates.
2. TITLE         One line, one emphasized phrase.
3. CONTEXT META  Role / team / scope, as short spans.
4. OUTCOME LINE  Business result.
5. LINKS         Optional.
```

- Back-link: `href="index.html"`, text `&#8592; All Projects`
- Filename: `<company>_casestudy.html` at the site root
- Voice: outcome-driven, collaborative framing

---

## Side Projects hub (`side_projects.html`)

The hub is the cover for all side projects. It uses the shared shell exactly (fonts, neutrals, nav, footer), with Side Projects as the active nav link.

Inside the content area it is free to be **more expressive than the work section**:
- Its own accent palette (override the accent tokens, add more if needed)
- One extra display font for content headings
- Custom components: cover section, project cards, imagery

It should still read as the same site as the homepage. The shell does that work, so the content area can take risks.

Each project appears on the hub as a card. A card links to that project's page. Projects without a page yet can show a status such as "Writeup coming."

**Open question: FrigoTime.** FrigoTime has a live beta page at `/frigotime/` with its own branding, written for beta testers (sign-up form, not hiring managers). It is currently deliberately unlinked from the portfolio and hidden from search engines. Options for the hub card: (a) link to the beta page as-is, (b) show the card with no link, (c) build a separate portfolio-facing FrigoTime page later. Undecided. Until decided, do not link to `/frigotime/` from the hub.

---

## Side project pages

Each side project page is designed on its own terms, to focus on whatever matters most for that project. Pages do not need to share fonts, colors, layout, nav, or footer with the rest of the site or with each other.

**The one requirement:** a visible back-link to the hub, near the top of the page. Style it to fit the page.

```html
<a href="../side_projects.html" class="back-link">&#8592; Side Projects</a>
```

**Exception:** the FrigoTime pages (`/frigotime/`, `/frigotime/help/`, `/frigotime/privacy/`) are tester-facing and have no back-link. Do not change, move, or rename anything in `frigotime/`; its URLs are in use by testers, the app, and email.

**Recommended, not required:** somewhere on the page, say what the project is and link to anything live (demo, GitHub). A visitor arriving from the hub should understand what they are looking at within a few seconds.

### Files and paths

- One folder per project: `<project>/index.html`, served at `nicolebechard.com/<project>/`. Same pattern as `frigotime/`.
- Images live as separate files inside the project folder (not base64), resized for web.
- Use **relative paths** (`../side_projects.html`, `../favicon.svg`, `image.png`). This matches the FrigoTime pages and works both on the live site and when a file is opened directly.
- Work-in-progress drafts stay outside the repo until they are ready to publish. The repo is public, so anything committed is visible on GitHub even if it is not linked.

---

## Checklists

### New side project page

1. Create `<project>/index.html` and put its images in the same folder.
2. Design the page freely.
3. Add the back-link to `../side_projects.html`.
4. Update that project's card on the hub to link to `<project>/`.
5. Add the page to `sitemap.xml` (unless it should stay unlisted).
6. QA: back-link works, relative paths resolve, mobile layout holds, no em dashes.

### Hub launch

1. Build `side_projects.html` with the shared shell.
2. Switch the nav to the 4-item version on every page that has a nav: `index.html`, `contact.html`, `404.html`, `blackbaud_casestudy.html`, `microsoft_casestudy.html`, `wrike_casestudy.html`, `gooddata_casestudy.html`, and the hub itself.
3. Check the nav at 640px width.
4. Add `side_projects.html` to `sitemap.xml` and confirm it is indexable.
5. Decide the FrigoTime question before linking to it.

---

## Voice (all pages)

- No em dashes. Use commas, colons, or restructure. HTML entities the site already uses: `&middot;` `&ndash;` `&rarr;` `&#8592;`.
- No arrogant or AI-sounding language.
- Work case studies use collaborative framing. Side project pages can say "I built," but stay grounded, not hype.
- No invented metrics. Side projects describe what was built and learned, not business results they did not have.
