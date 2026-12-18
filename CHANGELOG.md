# Changelog

All notable changes to this theme are documented here.
The format is loosely based on [Keep a Changelog](https://keepachangelog.com/).

## [3.0.3] - 2026-12-18

### Hotfix

- Move bundled JS from assets/js/vendor to assets/js/lib

## [3.0.2] - 2026-12-18

### Hotfix

- Use .Description instead of deprecated .Params.description

## [3.0.1] - 2026-12-18

### Hotfix

- Use /v3 module path so v3 resolves as a Hugo Module

## [3.0.0] - 2026-12-18

### Added

- Cybercore restyle
- Lavender primary and pride corner on top

### Documentation

- Update example palette post and style guide for cybercore

## [2.0.1] - 2026-12-07

### Hotfix

- Use /v2 module path so the theme resolves as a Hugo Module

## [2.0.0] - 2026-12-07

### Added

- Add Dart Sass installation and update compatibility for Hugo >= 0.156.0

## [1.5.0] - 2026-11-15

### Hotfix

- Read photo metadata via Image.Meta on Hugo >= 0.155.3

## [1.4.2] - 2026-11-15

### Added

- Adding some automation for the makefile

### Hotfix

- Makefile command fixed

## [1.4.1] - 2026-11-15

### Added

- Enhance image rendering with responsive picture elements

## [1.4.0] - 2026-09-27

### Changed

- Adjust padding for lists and refine marker spacing in SCSS

## [1.3.1] - 2026-09-27

### Changed

- Enhance heading styles and prose formatting in SCSS files

## [1.3.0] - 2026-09-20

### Hotfix

- Match footnote reference style to footnote list marker

## [1.2.2] - 2026-09-14

### Hotfix

- Don't default IndieAuth endpoints to indielogin.com

## [1.2.1] - 2026-09-14

### Other

- Fix 8 space error

## [1.2.0] - 2026-09-14

### Added

- Show social icons on the home page, fix invisible icon glyphs, add configurable IndieAuth endpoints

## [1.1.5] - 2026-09-14

### Other

- Fix 8 space in the ""

## [1.1.4] - 2026-09-14

### Added

- Add custom head partial for webmention and pingback support

## [1.1.3] - 2026-09-14

### Hotfix

- Improve readability of post metadata and secondary content

## [1.1.2] - 2026-09-13

### Added

- Add hotfix target to Makefile and improve image loading in bio and hcard templates

## [1.1.1] - 2026-09-13

### Added

- Add a comprehensive style guide for theme elements
- Add hotfix bump option and changelog group

### Hotfix

- Sync palette.yaml and web manifest to current green/blue tokens
- Update version to 1.1.1 in package.json

## [1.1.0] - 2026-09-10

### Added

- Switch changelog generation to git-cliff

## [0.1.1] - 2026-09-10

### Added

- Add GitHub Pages deployment workflow and update demo site URL
- Add multiple example posts with various content types
- Refactor SCSS structure and integrate TailwindCSS
- Introduce automated release cutting script
- Implement green and blue color palette redesign

### Changed

- Update all remaining palette references and examples

### Documentation

- Introduce detailed style guide for theme visual language

### Hotfix

- Update data source references in 88x31 badges and humanstxt
- Update Mastodon username for comments section
- Correct formatting and indentation in hugo.toml configuration
- Resolve mobile horizontal scroll and menu overlap with pride corner
- Collapse series list by default

### Miscellaneous Tasks

- Remove outdated example posts for clarity and maintenance
- Add GitHub Actions workflow for automated releases
- Add unreleased entry for color palette redesign

### Other

- Configurable pronouns / location / status in the footer
- Claude PR Assistant workflow
- Claude Code Review workflow

## [0.1.0] - 2026-09-08

### Other

- Add CyberLavandaTea Hugo theme (Tailwind v4, dark-only)
- Webrings in the footer
- Font Awesome type icons + opt-in LGBT+ corner
- Rewrite content/style-guide.md for the CyberLavandaTea theme
- All-English, ready as a standalone module
- Config-driven favicons + working webmentions
- Full Mastodon comments thread
- Prettier syndication labels
- Vendor the runtime libraries into the theme
- Fix search crash on special-character queries
- Configurable "Reference this post" box
- Make the webmention "Responses" block work
- Fix webmention data-page-url on `hugo server`
