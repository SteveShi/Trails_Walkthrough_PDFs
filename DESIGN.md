---
version: alpha
name: Trails Bracer Terminal PDF Design System
description: Publication-grade A4 Paged Media design system for the Falcom Trails Series 100% Walkthrough PDF Generator (templates/style.css).
colors:
  primary: "#0E3860"
  secondary: "#C99A32"
  tertiary: "#FFD54F"
  surface: "#FFFFFF"
  on-surface: "#2C3E50"
  quest-remake: "#1B5E20"
  boss-surface: "#FFFCF7"
  treasure-surface: "#FDFAF6"
  treasure-ink: "#78350F"
  monster-surface: "#F8FAFC"
  monster-ink: "#4338CA"
  tips-surface: "#FFFBEB"
  tips-ink: "#713F12"
  alert-surface: "#FEF9E7"
  alert-ink: "#7D6608"
  table-flow-header: "#1E293B"
  error: "#D32F2F"
typography:
  cover-title:
    fontFamily: "-apple-system, BlinkMacSystemFont, PingFang SC, Hiragino Sans GB, Microsoft YaHei, sans-serif"
    fontSize: 34.67px
    fontWeight: 900
    lineHeight: 1.2
    letterSpacing: 2.5px
  cover-subtitle:
    fontFamily: "-apple-system, BlinkMacSystemFont, PingFang SC, Hiragino Sans GB, Microsoft YaHei, sans-serif"
    fontSize: 17.33px
    fontWeight: 400
    lineHeight: 1.35
    letterSpacing: 1.5px
  headline-lg:
    fontFamily: "-apple-system, BlinkMacSystemFont, PingFang SC, Hiragino Sans GB, Microsoft YaHei, sans-serif"
    fontSize: 18px
    fontWeight: 800
    lineHeight: 1.3
    letterSpacing: 0.5px
  headline-md:
    fontFamily: "-apple-system, BlinkMacSystemFont, PingFang SC, Hiragino Sans GB, Microsoft YaHei, sans-serif"
    fontSize: 15.33px
    fontWeight: 700
    lineHeight: 1.35
  headline-sm:
    fontFamily: "-apple-system, BlinkMacSystemFont, PingFang SC, Hiragino Sans GB, Microsoft YaHei, sans-serif"
    fontSize: 13.33px
    fontWeight: 700
    lineHeight: 1.35
  body-md:
    fontFamily: "-apple-system, BlinkMacSystemFont, PingFang SC, Hiragino Sans GB, Microsoft YaHei, sans-serif"
    fontSize: 12.67px
    fontWeight: 400
    lineHeight: 1.55
  body-sm:
    fontFamily: "-apple-system, BlinkMacSystemFont, PingFang SC, Hiragino Sans GB, Microsoft YaHei, sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.5
  table-cell:
    fontFamily: "-apple-system, BlinkMacSystemFont, PingFang SC, Hiragino Sans GB, Microsoft YaHei, sans-serif"
    fontSize: 11.73px
    fontWeight: 400
    lineHeight: 1.45
  label-md:
    fontFamily: "-apple-system, BlinkMacSystemFont, PingFang SC, Hiragino Sans GB, Microsoft YaHei, sans-serif"
    fontSize: 10.67px
    fontWeight: 600
    lineHeight: 1.3
  label-sm:
    fontFamily: "-apple-system, BlinkMacSystemFont, PingFang SC, Hiragino Sans GB, Microsoft YaHei, sans-serif"
    fontSize: 10px
    fontWeight: 700
    lineHeight: 1.2
  mono-badge:
    fontFamily: "ui-monospace, SFMono-Regular, Menlo, monospace"
    fontSize: 10px
    fontWeight: 700
    lineHeight: 1.2
spacing:
  xs: 4px
  sm: 6px
  md: 10px
  lg: 12px
  xl: 16px
  card-pad-x: 14px
  card-pad-y: 10px
  card-gap: 12px
  table-margin-bottom: 18px
  page-margin-y: 60.47px
  page-margin-x: 52.91px
rounded:
  none: 0px
  xs: 2px
  sm: 3px
  md: 4px
  lg: 5px
  xl: 6px
  pill: 24px
  full: 9999px
components:
  chapter-header:
    backgroundColor: "{colors.primary}"
    textColor: "#FFFFFF"
    typography: "{typography.headline-lg}"
    rounded: "{rounded.lg}"
    padding: 10px
  quest-card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.md}"
    padding: "{spacing.card-pad-y}"
  boss-card:
    backgroundColor: "{colors.boss-surface}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.lg}"
    padding: "{spacing.lg}"
  treasure-card:
    backgroundColor: "{colors.treasure-surface}"
    textColor: "{colors.treasure-ink}"
    rounded: "{rounded.md}"
    padding: 9px
  monster-card:
    backgroundColor: "{colors.monster-surface}"
    textColor: "{colors.monster-ink}"
    rounded: "{rounded.md}"
    padding: 9px
  tips-card:
    backgroundColor: "{colors.tips-surface}"
    textColor: "{colors.tips-ink}"
    rounded: "{rounded.md}"
    padding: 9px
  alert-box:
    backgroundColor: "{colors.alert-surface}"
    textColor: "{colors.alert-ink}"
    typography: "{typography.table-cell}"
    rounded: "{rounded.md}"
    padding: 8px
  badge-main:
    backgroundColor: "{colors.primary}"
    textColor: "#FFFFFF"
    typography: "{typography.label-sm}"
    rounded: "{rounded.sm}"
    padding: 4px
  badge-remake:
    backgroundColor: "{colors.quest-remake}"
    textColor: "#FFFFFF"
    typography: "{typography.label-sm}"
    rounded: "{rounded.sm}"
    padding: 4px
  badge-missable:
    backgroundColor: "{colors.error}"
    textColor: "#FFFFFF"
    typography: "{typography.label-sm}"
    rounded: "{rounded.sm}"
    padding: 4px
  data-table-header:
    backgroundColor: "{colors.primary}"
    textColor: "#FFFFFF"
    typography: "{typography.table-cell}"
    padding: 7px
  flow-table-header:
    backgroundColor: "{colors.table-flow-header}"
    textColor: "#FFFFFF"
    typography: "{typography.table-cell}"
    padding: 5px
---

# Trails Bracer Terminal PDF Design System

## Overview

`Trails_Walkthrough_PDFs` generates standalone, high-density A4 vector walkthrough books for all 12 core titles in Nihon Falcom's *The Legend of Heroes: Trails Series* via HTML5 + CSS3 Paged Media rendered through Headless Chrome (`templates/style.css`).

The visual identity follows a **Bracer Terminal** (*游击士终端*) editorial manual aesthetic: authoritative Orbal Navy headers, Liberl/Erebonian Gold dividers, crisp ivory-white reading pages engineered for tablet and print clarity, and strict semantic color-coding so players never miss a time-limited quest, BP/AP bonus choice, or remake-exclusive addition.

## Colors

### Brand & Page Foundation (`templates/style.css`)

- **Primary / Orbal Blue (`#0E3860`, gradient `#1A5276`, deep `#081D33`)**: Full-bleed cover radial gradient, chapter header banners, data table headers, main quest borders, and TOC accents.
- **Secondary / Bracer Gold (`#C99A32`) & Tertiary / Starlight Gold (`#FFD54F`)**: Running page-header rule (`0.5pt`), chapter banner left stripe (`6px`), section header bar (`4px`), step bullets (`▸`), cover orbment rings, and remake badge borders.
- **Neutral (`#FBFCFD`) & Surface (`#FFFFFF`)**: Cool ivory page canvas with pure white cards and subtle `#F8FAFC` zebra-striped table rows.
- **On-Surface (`#2C3E50`) & Secondary Ink (`#34495E`)**: Deep slate text calibrated for extended screen/tablet reading without harsh pure-black glare; `#7F8C8D` and `#95A5A6` handle running headers, footers, and metadata labels.

### Semantic Domain Coding

Every gameplay element maps to a dedicated accent stripe and tinted surface:

- **Main Quest**: Orbal Blue `#0E3860` on `#FFFFFF`.
- **Side Quest**: Cerulean `#2980B9` on `#FDFEFE`.
- **Remake Exclusive / Changed**: Forest Green `#1B5E20` on `#F4FBF7` (badges bordered with `#FFD54F`).
- **Missable / Time-Limited Warning**: Crimson `#D32F2F` (inline alert quote `#EF4444` on `#FEF2F2` with `#991B1B` text).
- **Boss Strategy**: Burnt Orange `#D35400` border, `#B93800` title, `#FFFCF7` warm gradient card, `#E67E22` strategy inset.
- **Treasure Checklist**: Amber `#D97706` border on `#FDFAF6` (`#92400E` header, `#78350F` list).
- **Battle Notebook / Monsters**: Indigo `#6366F1` border on `#F8FAFC` (`#4338CA` header, `#EEF2FF` tags).
- **Gameplay Tips & Alerts**: Gold `#EAB308` on `#FFFBEB` (`.tips-card`) and `#F39C12` on `#FEF9E7` (`.alert-box`); dialogue choice highlights use `#FEF08A` with `#854D0E` bold text; bonus points use `#B91C1C`.
- **Collectible Category Spec Reference**: Books `#3949AB`, Cooking `#F57C00`, Fishing `#00897B`, Chests `#6D4C41`.

## Typography

Native CJK-first sans-serif stack (`-apple-system, BlinkMacSystemFont, "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", sans-serif`) for razor-sharp vector PDF glyphs across macOS, iPadOS, and Windows:

- **Cover Hierarchy**: `26pt` (`34.67px`) Black (`900`) title with `2.5px` tracking; `13pt` (`17.33px`) subtitle in `#FFD54F`; `11pt` uppercase `#C99A32` tagline (`4px` tracking).
- **Chapter & Section Headings**: `13.5pt` (`18px`) Extra-Bold (`800`) `.chapter-header`; `11.5pt` (`15.33px`) Bold (`700`) `.section-header`; `10pt`–`10.5pt` card titles.
- **Body & Dense Walkthrough Steps**: `9.5pt` (`12.67px`, `line-height: 1.55`) base body; `9pt` (`12px`, `line-height: 1.5`) step lists; `8.5pt`–`8.8pt` tables and callouts; `7.5pt` (`10px`) Bold uppercase/compact badges; `8pt`–`8.5pt` running headers and page counters.

*(YAML frontmatter dimensions express exact CSS `pt` values converted to `px` at 96 dpi (`1pt = 1.333px`) for spec compliance; `templates/style.css` authoritatively uses `pt` and `mm` for print accuracy.)*

## Layout

- **Page Geometry (`@page`)**: Standard A4 Portrait (`210mm x 297mm`) with `16mm` top/bottom margins and `14mm` left/right margins (`@page :first` sets `margin: 0` for the full-bleed cover).
- **Running Margin Boxes**: `@top-left` / `@top-right` bordered with `0.5pt solid #C99A32`; `@bottom-left` series footer and `@bottom-right` `Page counter(page)` in `#0E3860` bordered with `0.5pt solid #E0E0E0`.
- **Document Pagination Structure**:
  1. Full-bleed Cover Page (`min-height: 297mm`, `break-after: page`)
  2. Two-column Interactive TOC & Overview (`break-after: page`)
  3. Chapter Modules (`break-before: page` on `.chapter-container` and `.appendix-container`)
- **Pagination Safety**: Every `.overview-card`, `.quest-card`, `.boss-card`, `.exploration-card`, `.treasure-card`, `.monster-card`, `.tips-card`, `.alert-box`, `.tactical-quote-box`, `.flow-table-container`, and `table.data-table tr` MUST enforce `break-inside: avoid; page-break-inside: avoid;`. Repeating headers use `thead { display: table-header-group; }`, and `.timeline-divider` uses `break-after: avoid`.

## Elevation & Depth

Optimized for print and crisp PDF rendering with `-webkit-print-color-adjust: exact; print-color-adjust: exact`:

- **Cover**: Deep radial gradient (`#154360` → `#0E3860` → `#081D33`) with concentric dashed (`240mm`) and solid (`170mm`) orbment decoration rings and `0 2px 10px rgba(0, 0, 0, 0.6)` title shadow.
- **Content Pages**: Flat editorial hierarchy driven by `1px` perimeter borders and thick `4px`–`6px` semantic left accent bars, supported only by ultra-subtle shadows (`0 1px 4px rgba(0, 0, 0, 0.03)` to `0 2px 6px rgba(14, 56, 96, 0.15)`).

## Shapes

Compact, utilitarian handbook geometry suited for high information density on A4 paper:

- `2px` (`xs`) for inline `.choice-highlight` text markers.
- `3px` (`sm`) for `.badge`, `.monster-tag`, `.boss-enemies`, and `.timeline-divider`.
- `4px` (`md`) for standard cards (`.quest-card`, `.overview-card`, `.exploration-card`, `.treasure-card`, `.monster-card`, `.tips-card`, `.alert-box`) and data tables.
- `5px`–`6px` (`lg`/`xl`) for `.chapter-header`, `.boss-card`, `.table-of-contents`, and `.cover-feature-item`.
- `24px` (`pill`) for `.cover-badge` and `50%` circles for cover orbment rings.

## Components

- **Chapter Header (`h1.chapter-header`)**: Orbal Blue horizontal gradient (`#0E3860` → `#1A5276`), `6px` gold left accent bar, `10px 16px` padding, flex space-between layout for chapter title and BP/AP summary.
- **Quest & Exploration Cards**: White/tinted card with `1px` border, `4px` semantic left bar, split header (`quest-header`), and custom gold/slate triangle (`▸`) step items.
- **Boss Strategy Card (`.boss-card`)**: Warm `#FFFCF7` → `#FFFFFF` vertical gradient, `5px` `#D35400` left border, enemy pill tag (`#F7EDE2`), and indented `.boss-strategy` tactical box.
- **Semantic Badges (`.badge-*`)**: `2px 6px` padding, `3px` radius, `7.5pt` Bold (`700`) labels for Main (`#0E3860`), Side (`#2980B9`), Remake (`#1B5E20` + `#FFD54F` border), Missable (`#D32F2F`), BP/AP (`#C99A32` in `templates/style.css`; `#FFB300` / `#1A1A1A` in design spec), and Category (`#ECEFF1` / `#455A64`).
- **Data & Flow Tables**: Full-width collapsed tables with repeating `thead` (`#0E3860` for collectibles, `#1E293B` for in-flow summaries, `#1E1E24` for character notes) and `#F8FAFC` alternating rows.

## Do's and Don'ts

- **Do** declare `break-inside: avoid; page-break-inside: avoid;` on every card, callout box, and table row, and `display: table-header-group` on every `<thead>`.
- **Do** enforce `print-color-adjust: exact` so Chrome Headless preserves dark cover backgrounds, semantic badges, and tinted cards in PDF output.
- **Do** maintain strict semantic color consistency across all 12 Trails volumes (Crimson for missables, Forest Green + Gold for Remake additions, Burnt Orange for Boss cards).
- **Don't** omit `@page :first { margin: 0; }` or let running headers/footers bleed onto the cover page.
- **Don't** use web-only hover dependencies, translucent backdrop blurs, or unpaginated large containers that split awkwardly across A4 page breaks.
- **Don't** replace semantic `<h1>`/`<h2>`/`<h3>` headings with styled `<div>`s, as Headless Chrome relies on heading semantics to generate the PDF outline bookmark tree.
