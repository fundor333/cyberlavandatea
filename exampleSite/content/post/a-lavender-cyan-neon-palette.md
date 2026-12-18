+++
title = "A lavender + cyan neon palette"
date = 2026-09-05T09:00:00+02:00
description = "Six semantic roles, two neon hues on a violet-black void, everything else derived by opacity."
tags = ["design", "css", "accessibility", "cybercore"]
categories = ["dev"]
aliases = ["/post/a-blue-green-dark-palette/"]
+++

The theme uses **six roles**: Primary (lavender), Content, Links (cyan),
Visited (periwinkle), Background, Inactive. Surfaces, borders and glows are
mixes of those tokens over a violet-black Background, so no extra hue enters
the *chrome*.

An unvisited link is **cyan**; a [visited link](#) is periwinkle; on `:hover`
it turns lavender and picks up a soft neon glow. The glow is kept for
*state*: hover, the active menu item, prompts. A page at rest stays easy to
read.

Lavender and cyan sit far apart on the hue wheel, so "this is
interactive" and "this is a link" never blur together. The only place they
meet is the neon gradient on the navbar, the footer and `hr`: lavender →
periwinkle → cyan.

Every text pairing clears WCAG AA, and body text, links and Primary reach
AAA.[^1] The CRT scanlines darken the page by a few percent at most, and the
ratios are measured without them.

[^1]: Primary `#C084FF` on Background `#0A0612` measures ~7.6:1, past the
    7:1 AAA threshold for normal text — see the [style guide](/style-guide/)
    for the full contrast table.
