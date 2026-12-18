+++
title = "Style Guide"
description = "Every element the theme styles, on one page: headings, lists, links, images, quotes, tables, code and the color/type reference."
date = 2026-09-13T09:00:00+02:00
tags = ["design", "reference"]
toc = true
+++

This page exists to be looked at, not read — every element CyberLavandaTea
styles, rendered once, in order, so a change to `_tokens.scss` or
`_components.scss` shows up here first. It also proves the small stuff
still works: footnotes,[^1] for instance. The cybercore atmosphere (neon
grid, scanlines, glitch) is described at the [bottom of the page](#cybercore-effects).

# This is a heading level one

Rendered with the display face at its largest, an anchor `id` from its
slug, and a pilcrow (`¶`) that fades in on hover — the same render hook
handles every level below. Each level has its own voice rather than just
a smaller size, so the hierarchy reads at a glance.

## This is a heading level two

Still the display face, a step down, with a hairline underneath and a
short Primary segment at its start — in prose it opens a section, so it
doubles as a divider. Also the level this page uses for its own section
headers, which is why it shows up nested under "Heading level one" in the
table of contents above.

### This is a heading level three

Drops to the body face, bold, in neon Primary lavender: a sub-section title that
stands out from the paragraph without competing with the h2 above it.

#### This is a heading level four

A mono, uppercase, letter-spaced label in Inactive violet-grey, prefixed with a
Primary `//` — like a comment tag in a config file.

## Body text

This theme renders Goldmark's Markdown plus a handful of render hooks of
its own. Inline styles work as expected: *emphasis*, **strong emphasis**,
`inline code`, and a link to [Hugo](https://gohugo.io/) — external, so it
picks up the outbound arrow.

## Lists

An unordered list, nested one level, in the tree-triangle marker:

- Static site generators
  - Hugo (Go — this site)
  - Eleventy (Node)
  - Zola (Rust)
- Build tooling
  - Tailwind CSS v4
  - Dart Sass

And an ordered list, in zero-padded mono indices, because sequence
matters here:

1. Write Markdown in `content/`.
2. Hugo compiles templates and Markdown into static HTML.
3. Tailwind processes `assets/css/main.css` and purges unused utilities.
4. `public/` ships to a static host.

## Links

An unvisited link is Link-cyan, like the one to [Hugo](https://gohugo.io/)
above. This link back to [the Lists section](#lists) turns Visited-periwinkle
once you've clicked it. On `:hover` or `:focus` any link switches to
Primary lavender with a glow, with a focus ring for keyboard navigation.

## Images

A lone image becomes a `<figure>` with a caption, centered:

![Mountain lake](https://picsum.photos/id/1015/1000/560 "A placeholder photo, because every style guide needs one")

## Quote

> The full layout is written in plain CSS, so the theme renders correctly
> even without Tailwind's content detection.

## Tables

| Format | Path | Consumed by |
|---|---|---|
| RSS | `/index.xml` | most feed readers |
| Atom | `/atom.xml` | feed readers, PubSubHubbub |
| JSON Feed | `/index.json` | JSON Feed readers |
| SearchIndex | `/search.json` | this site's own client-side search |

## Code

```go
// buildIndex writes the search index used by /search.
const maxResults = 40

func buildIndex(posts []Post) (string, error) {
	count := 0
	for _, p := range posts {
		if p.Draft {
			continue
		}
		count++
	}
	return fmt.Sprintf("indexed %d posts", count), nil
}
```

## Buttons

<p><a class="btn" href="/search/">Try the search →</a></p>

## Color & type reference

<style>.style-guide-swatch{display:inline-block;width:0.85em;height:0.85em;border-radius:0;vertical-align:-0.05em;margin-right:.5em;border:1px solid var(--color-border);}</style>

The same six roles, read live from `assets/scss/_tokens.scss` (each swatch
is painted with its own `--color-*` token, so it follows any override):

| Role | | Hex |
|---|---|---|
| Primary | <span class="style-guide-swatch" style="background:var(--color-primary)"></span> | `#C084FF` lavender |
| Content | <span class="style-guide-swatch" style="background:var(--color-content)"></span> | `#ECE8FF` |
| Background | <span class="style-guide-swatch" style="background:var(--color-background)"></span> | `#0A0612` violet-black |
| Link | <span class="style-guide-swatch" style="background:var(--color-link)"></span> | `#00F0FF` cyan |
| Visited | <span class="style-guide-swatch" style="background:var(--color-visited)"></span> | `#8FA8E8` periwinkle |
| Inactive | <span class="style-guide-swatch" style="background:var(--color-inactive)"></span> | `#8E87AD` |

And the typefaces that carry it:

| Role | Typeface |
|---|---|
| Display | Orbitron — h1, h2 (uppercase) |
| Body | Chakra Petch — body text, h3, post titles |
| Mono | Share Tech Mono — nav, meta, tags, buttons, code, list markers, h4 |
| Signature | Sig Font, cursive fallback |

## Cybercore effects

The atmosphere lives in its own file, `assets/scss/_cybercore.scss`:

- a neon grid behind the page, with a lavender glow from the top and a
  cyan one from the bottom;
- CRT scanlines and a vignette over everything, which never catch clicks;
- a chromatic glitch on page titles, once on load and again on hover;
- a blinking `_` cursor on the list headings, which read like shell prompts;
- notched corners on code blocks, quotes, the TOC, tags and buttons.

All of it switches off under `prefers-reduced-motion`, forced colors and
print. Remove `@use "cybercore";` from `main.scss` for a flat version of the
same palette.

[^1]: Goldmark's footnote extension, rendered automatically below — and yes, it's an `<ol>`, so it gets the same zero-padded markers as every other numbered list on this page.
