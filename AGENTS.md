# AGENTS.md

This file provides guidance to coding agents when working with code in this repository.

## Project overview

Personal speaker website for Lena Fuhrimann (cloudlena.ch), hosted on GitHub Pages. A single self-contained HTML file, `index.html`, hosted at the root, plus static assets (`images/`, `fonts/`, `feed.xml`, `llms.txt`, favicons).

## Architecture

`index.html` is a plain, self-contained HTML/CSS/JS file — no build step, no framework, no bundler. Open it directly in a browser.

- **HTML**: Static structure — topbar, hero, controls (filter tabs + search input), feed container, footer. All feed entries are static `<article class="item">` markup directly in `#list` — the page is fully readable and crawlable with JavaScript disabled. The controls bar and results line only work with JS, so they're hidden without it (`html:not(.js)`).
- **CSS**: Inlined in `<style>`. TokyoNight-inspired dark palette. Fira Code is self-hosted: a variable woff2 (latin subset, weights 300–700) in `fonts/`, preloaded and declared via `@font-face` (SIL OFL, license in `fonts/OFL.txt`). The only third-party request is the Google Tag Manager container (`GTM-P4NC2FC7`), loaded async at the top of `<head>`. The scroll-in fade animation is scoped under a `.js` class (added by an early inline script in `<head>`) so items stay visible by default when JS doesn't run.
- **Data**: Lives directly in the static `<article class="item">` markup in `#list` — there is no JS array. See "Adding content" below for the per-entry template.
- **JS**: A `<script>` block at the bottom of the file progressively enhances the static list — filter tabs, live search (matches each item's meta row, title, venue and description — not the CTA label), tab counts, IntersectionObserver for scroll-in animations, click-to-expand for the description reveal (hover/focus reveal is pure CSS), keyboard shortcuts (`/` focuses search, `Esc` clears). None of it is required to see or read the feed content.
- **Accessibility**: Each entry's description is always exposed to assistive tech, even when visually collapsed. The CTA button inside `.reveal` duplicates the title link, so its `.actions` wrapper is permanently `aria-hidden` and the button has `tabindex="-1"` — no JS syncs these. Motion (smooth scroll, pulsing LED, blinking caret, fade-in) is disabled under `prefers-reduced-motion: reduce`.

## Design tokens

Dark palette: `#1a1b26` background, `#c0caf5` primary text, `#bb9af7` accent purple, `#9ece6a` green. Display font is Fira Code (monospace); terminal-style `lena_` branding.

## Local preview

Open `index.html` directly in a browser — no server needed. Chromium-based browsers block the self-hosted font over `file://`, so the page falls back to the system monospace font there; to see Fira Code, use Firefox or serve the folder (e.g. `python3 -m http.server`).

## Deployment

GitHub Pages serves the file directly from `index.html` at the root URL. The deploy workflow copies the repo into `_site/` minus repo-only files (`.git`, `.github`, `AGENTS.md`, `README.md`, `LICENSE`) — exclude any new repo-only file there too.

## Adding content

Add a new `<article class="item">` block directly inside `<div class="list" id="list">` in `index.html`. Entries are listed in plain document order with no sorting — insert the new block at the position matching its date, don't just append, and keep the list in date-descending order.

Template (fill in the placeholders, drop the poster `<span class="play">` if the URL doesn't point to a video recording, e.g. on `youtube.com` or a conference's own video page):

```html
<article class="item" data-type="TYPE">
  <div class="poster" aria-hidden="true">
    <img src="images/THUMB.webp" alt="" loading="lazy" />
    <span class="play">▶</span>
    <!-- ▶ for talk, ♪ for podcast; omit <span class="play"> entirely for post/oss or links that aren't video recordings -->
  </div>
  <div class="body">
    <div class="metarow">
      <span class="badge">LABEL</span>
      <time class="date" datetime="YYYY-MM">Mon YYYY</time>
      <span class="sep">·</span>
      <span class="meta">META</span>
    </div>
    <h3>
      <a href="URL" target="_blank" rel="noopener noreferrer">TITLE</a
      ><span class="arr" aria-hidden="true">↗</span>
    </h3>
    <div class="where">@ WHERE · CITY</div>
    <div class="reveal">
      <div>
        <p class="desc">DESC</p>
        <div class="actions" aria-hidden="true">
          <a
            class="btn sm"
            href="URL"
            target="_blank"
            rel="noopener noreferrer"
            tabindex="-1"
            >ACTION ↗</a
          >
        </div>
      </div>
    </div>
  </div>
</article>
```

- `TYPE` / `LABEL` (same value, lowercase): `talk`, `podcast`, `post`, or `oss`.
- `THUMB`: a locally downloaded thumbnail in `images/` (e.g. `yt-<videoId>` for YouTube). Every entry needs one — there's no text-only poster variant.
- `ACTION`: for `youtube.com` URLs use "▶&nbsp; Watch on YouTube" (talk) or "Listen / watch" (podcast); for a talk recording hosted elsewhere (e.g. a conference's own video page) use "▶&nbsp; Watch recording"; otherwise "View talk" (talk), "View episode" (podcast), "Read article" (post), "View on GitHub" (oss).
- Entry numbers are drawn by a CSS counter (`.item::before`), and the poster hover shade is `.poster::after` — no markup needed, and entries never need renumbering.
- The tab counts and the results line are computed by JS on load — no numbers to bump.
- `datetime` on the `<time>` is the same month in `YYYY-MM` form (e.g. `2026-11` for `Nov 2026`).
- Escape `&`, `<`, `>`, `"` in any field that lands in an attribute or text (e.g. `&` → `&amp;`).

Whenever an entry is added, also add a matching `<item>` to `feed.xml` (see below) so the RSS feed stays in sync, and bump both `<lastmod>` in `sitemap.xml` and `dateModified` in the `ProfilePage` JSON-LD to today's date.

## SEO / GEO

- Canonical URL is `https://cloudlena.ch/` (with trailing slash) everywhere: `canonical`, `og:url`, JSON-LD, `sitemap.xml`, `feed.xml`.
- Identity lives in the `ProfilePage` → `Person` JSON-LD in `<head>`. When the speaking focus shifts, update the `<title>`/`og:title`, the meta/og description, the JSON-LD `description`/`knowsAbout`, the hero `.bio`/`.topics`, the `feed.xml` channel `<description>` and `llms.txt` together so they don't drift apart.
- Headings: one `h1` (name), a visually hidden `h2` for the feed, and an `h3` per entry.
- `llms.txt` (llmstxt.org format) is a short identity summary for LLM crawlers. It deliberately lists no individual entries and points to `index.html` and `feed.xml` instead, so it doesn't need updating when entries are added.
- Keep venue names and city spellings consistent across entries (e.g. always `Zürich`, `Genève`), using the `@ VENUE · HOST · CITY` pattern.
- Favicons: `favicon.svg` is the source; `favicon.ico` (16/32/48) and `apple-touch-icon.png` (180) are rendered from it.

## RSS feed

`feed.xml` is a static RSS 2.0 file at the repo root, manually kept in sync with the entries in `index.html` — it is not auto-generated. Each `<item>` needs `title`, `link`, `guid isPermaLink="true"` (same as `link`), `pubDate` (RFC 822, first of the month per entry's `date`, e.g. `Mon, 01 Jun 2026 00:00:00 GMT`), `category` (by type: `talk` → `Conference talk` (used for every talk, incl. meetups and panels), `podcast` → `Podcast guest`, `post` → `Article`, `oss` → `Open source`), and `description` (the entry's `desc`, with `" (where · city)"` appended). New items go at the top, right after `<lastBuildDate>`, which should also be bumped to the new newest entry's date.

## Instructions

- Never add yourself as a commit author
