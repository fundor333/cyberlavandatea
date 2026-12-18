# CyberLavandaTea — Style Guide

This document describes the visual language of the theme: color system,
typography, spacing, components and motion. It is the canonical reference for
anyone extending the theme or overriding its tokens from a site config. The
single source of truth for the values below is
[`assets/scss/_tokens.scss`](../assets/scss/_tokens.scss); this guide explains
*why* those values are what they are.

The aesthetic is **cybercore**: a violet-black void, a neon grid, magenta and
cyan light, CRT scanlines, terminal prompts and hard, notched corners. It
should feel like a late-night terminal session, not a sci-fi movie poster —
the effects are atmospheric and never get between the reader and the text.

## 1. Principles

- **Dark-only, by design.** There is no light-mode toggle and none is
  planned. `assets/js/theme.js` locks `class="dark"` before first paint, and
  `color-scheme: dark` is set on `:root` so native form controls, scrollbars
  and the browser UI stay dark too.
- **Two neons, nothing else.** The chrome uses exactly two hues — one accent
  (magenta) and one signal color (cyan) — plus a lavender for visited links
  and violet-tinted neutrals. Every other visible color (surfaces, borders,
  glows, gradients) is *derived* from those tokens with `color-mix()`, never
  a new literal.
- **Atmosphere is a separate layer.** Grid, horizon glow, scanlines,
  vignette and glitch live in `assets/scss/_cybercore.scss`. They are
  `pointer-events: none`, built from tokens, and switched off under
  `prefers-reduced-motion`, `forced-colors` and print. Deleting that one
  `@use` gives back a clean, flat version of the same theme.
- **Plain CSS first.** The full layout is written in plain CSS
  (`assets/scss/_components.scss`); Tailwind utilities are a convenience for
  site authors, not a rendering dependency.
- **Tokens, not literals.** Every rule reads color from a `--color-*` custom
  property (or a `color-mix()` built from one).

## 2. Color system

### 2.1 The six roles

| Role | Token | Hex | Used for |
|---|---|---|---|
| Primary | `--color-primary` | `#FF2BD6` | magenta — accent/brand, `:hover`/`:focus`, active nav, focus ring, prompts (`>`), list markers, keywords in code |
| Content | `--color-content` | `#ECE8FF` | body text, headings, `strong` |
| Background | `--color-background` | `#0A0612` | `body`, navbar, footer — violet-black void |
| Link | `--color-link` | `#00F0FF` | cyan — unvisited links, inline code, tags, strings in code, added-diff lines |
| Visited | `--color-visited` | `#B48CFF` | lavender — `a:visited`, the signature line (the "Lavanda" in the name) |
| Inactive | `--color-inactive` | `#8E87AD` | meta text, dates, placeholders, code comments |

Magenta and cyan sit opposite each other on the hue wheel, so "this is
interactive/brand" and "this is a link/string" never blur together. The
neon-line gradient (`--neon-line`, magenta → lavender → cyan) is the only
place all three meet, and it is used purely as a divider.

### 2.2 Derived surfaces

Surfaces and borders are Content mixed into Background at a fixed opacity,
so they stay in proportion if either token is retuned.

| Token | Hex | Formula | Used for |
|---|---|---|---|
| `--color-surface` | `#1C1825` | Content @ 8% over Background | `code`, `pre`, `.toc`, `blockquote`, `tr:nth-child(even)` |
| `--color-surface-2` | `#25212E` | Content @ 12% over Background | surface hover state |
| `--color-border` | `#2A2633` | Content @ 14% over Background | dividers, component borders |

### 2.3 Syntax (Chroma) tints

| Token | Hex | Derived from | Used for |
|---|---|---|---|
| `--color-code-fn` | `#9FF8FF` | light tint of Link | function/class names |
| `--color-code-num` | `#FF8AE8` | light tint of Primary | numbers, constants |
| `--color-code-err` | `#FF4D6D` | standalone | errors, removed-diff lines |

Keywords additionally get a faint magenta glow.

### 2.4 Glow

Neon is suggested with `text-shadow` / `drop-shadow`, never with colored
box-shadows on large areas. Two tokens cover it: `--glow-primary` and
`--glow-link` (a tight 6px halo plus a soft 18px bloom). Glow is reserved for
*state* — hover, active nav item, prompts, icons — so a resting page stays
readable.

### 2.5 Contrast

Every text pairing clears WCAG AA (4.5:1) for normal text:

| Pairing | Ratio | Level |
|---|---|---|
| Content on Background | ~16.8:1 | AAA |
| Link on Background | ~14.2:1 | AAA |
| Visited on Background | ~7.8:1 | AAA |
| Primary on Background | ~6.3:1 | AA |
| Background on Primary (buttons, selection) | ~6.3:1 | AA |
| Inactive on Background | ~5.9:1 | AA |
| Primary / Inactive on Surface | ~5.4 / 5.2:1 | AA |

Scanlines darken the page by a few percent at most; ratios above are
measured without them.

## 3. Typography

| Role | Token | Stack | Used for |
|---|---|---|---|
| Display | `--font-display` | `"Orbitron", "Audiowide", …` | `h1`/`h2` (uppercase), author name |
| Body | `--font-sans` | `"Chakra Petch", "Rajdhani", …` | body copy, `h3`, post titles in lists |
| Mono | `--font-mono` | `"Share Tech Mono", ui-monospace, …` | nav, meta/dates, tags, buttons, TOC label, prompts, code |
| Signature | `--font-signature` | `"Sig Font", "Ocean Trace", …, cursive` | the "written by a human" line |

Orbitron is wide and loud, so it is used only for the two top heading levels.
Chakra Petch — a squared, slightly technical grotesque — carries running
text at 1.0625rem / 1.65. Share Tech Mono is the "terminal" voice for every
piece of UI furniture.

All three are loaded from Google Fonts by default via `params.fonts.display`,
`.body` and `.mono`; a site can self-host instead. The previous faces
(Audiowide, Rajdhani) remain in the stacks as fallbacks.

## 4. Layout & spacing

- **Content width**: `.wrapper` caps at `46rem`, centered.
- **Corners**: no border-radius. Panels (`pre`, `blockquote`, `.toc`,
  `.toot`) are cut with `--clip-notch` (12px diagonal on the top-right and
  bottom-left corners); small elements (tags, buttons, back-to-top) with
  `--clip-notch-sm` (6px). The author avatar is a hexagon.
- **Rules**: the navbar, footer and `hr` use the neon gradient; separators
  between list items and article sections are dashed.
- **Rhythm**: prose (`.e-content`) uses a flat `margin-top: 1.1rem` on every
  direct child.

## 5. Components

- **Navbar**: sticky, translucent with backdrop blur, neon gradient bottom
  edge. Items are mono uppercase; the active one is `[bracketed]` in
  Primary with a glow. Collapses to a checkbox-driven menu below 640px.
- **List headings** (`.post-list-heading`, `.post-year`): shell prompts —
  `> RECENT POSTS_` in cyan mono, with a blinking magenta cursor.
- **Post items**: on hover, a magenta left bar and a fading magenta wash.
- **Headings in prose**: `h1` has a permanent chromatic-aberration shadow
  and glitches once on load and on hover; `h2` is prefixed with `> ` and
  underlined by a magenta→cyan segment; `h3` is neon Primary; `h4` is a
  `// ` mono label.
- **Code**: inline code is cyan on a cyan-tinted chip; `pre` sits on Surface
  with a cyan left edge and a notched corner.
- **Blockquote**: notched panel, magenta left edge, magenta wash fading
  right.
- **Tables**: header row in mono uppercase Primary.
- **Tags**: cyan mono chips (`#tag`), filled magenta on hover.
- **Buttons** (`.btn`): filled Primary, mono uppercase, notched; hover swaps
  to cyan.
- **Lists**: `▸` and zero-padded `01` markers in mono Primary; footnote refs
  match.

## 6. Motion

- `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)` for every state transition
  (120–150ms).
- Ambient motion is limited to three effects: the cursor blink on list
  headings, a rare scanline flicker, and the one-shot `h1` glitch.
- Under `prefers-reduced-motion: reduce` all three are removed outright and
  every transition is shortened to near-zero
  (`assets/scss/_reduced-motion.scss`, `assets/scss/_cybercore.scss`).

## 7. Customizing the palette

Override the `@theme` custom properties from a site-level stylesheet loaded
after the theme's (see `custom-head` in the README), or fork
`assets/scss/_tokens.scss`. Keep one accent hue and one signal hue, derive
surfaces from Content-over-Background, and re-check the pairings in §2.5. To
drop the atmosphere but keep the palette, remove `@use "cybercore";` from
`assets/scss/main.scss`, or override `--notch: 0` to square off every corner.
