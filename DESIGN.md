---
name: PaiYo
description: The public site for PaiYo (Track, Budget & Save), dressed in the Android app's own look.
colors:
  primary: "#3629B7"
  primary-deep: "#281C9D"
  primary-soft: "#5655B9"
  primary-mist: "#A8A3D7"
  on-band-hover: "#E7E5F7"
  tint: "#F2F1F9"
  paper: "#FFFFFF"
  heading: "#26262B"
  ink: "#343434"
  mute: "#5F5F69"
  hairline: "#E6E5F0"
  bezel: "#111114"
  category-indigo: "#5655B9"
  category-saffron: "#EE6416"
  category-green: "#16A274"
  category-mustard: "#C98A00"
  category-rose: "#E0405F"
  category-blue: "#1A7FE0"
  dark-band: "#16123A"
  dark-accent: "#B4AEF0"
  dark-accent-hover: "#CDC8F6"
  dark-bg: "#000000"
  dark-tint: "#0E0E14"
  dark-card: "#15151D"
  dark-heading: "#F4F4F6"
  dark-ink: "#ECECEC"
  dark-mute: "#A3A3AD"
  dark-hairline: "#2A2A33"
typography:
  display:
    fontFamily: "Poppins, system-ui, sans-serif"
    fontSize: "clamp(38px, 4.8vw, 58px)"
    fontWeight: 600
    lineHeight: 1.08
    letterSpacing: "-0.02em"
  page-title:
    fontFamily: "Poppins, system-ui, sans-serif"
    fontSize: "clamp(30px, 4.2vw, 44px)"
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: "-0.01em"
  headline:
    fontFamily: "Poppins, system-ui, sans-serif"
    fontSize: "clamp(26px, 3.2vw, 36px)"
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: "-0.015em"
  reading-headline:
    fontFamily: "Poppins, system-ui, sans-serif"
    fontSize: "clamp(22px, 2.6vw, 28px)"
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: "-0.01em"
  title:
    fontFamily: "Poppins, system-ui, sans-serif"
    fontSize: "17px"
    fontWeight: 600
    lineHeight: 1.35
  lead:
    fontFamily: "Poppins, system-ui, sans-serif"
    fontSize: "18px"
    fontWeight: 400
    lineHeight: 1.65
  body:
    fontFamily: "Poppins, system-ui, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.65
  body-small:
    fontFamily: "Poppins, system-ui, sans-serif"
    fontSize: "15px"
    fontWeight: 400
    lineHeight: 1.65
  label:
    fontFamily: "Poppins, system-ui, sans-serif"
    fontSize: "14px"
    fontWeight: 500
    lineHeight: 1.2
  mono:
    fontFamily: "ui-monospace, Cascadia Mono, Menlo, Consolas, monospace"
    fontSize: "0.86em"
rounded:
  code: "6px"
  coin: "8px"
  icon-tile: "12px"
  card: "16px"
  sheet: "28px"
  phone: "44px"
  pill: "999px"
spacing:
  gutter: "20px"
  grid-gap: "20px"
  card: "24px"
  section: "80px"
  section-phone: "60px"
  wrap: "1120px"
  read: "700px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.paper}"
    typography: "{typography.body}"
    rounded: "{rounded.pill}"
    padding: "12px 26px"
    height: "48px"
  button-primary-hover:
    backgroundColor: "{colors.primary-deep}"
  button-on-band:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.primary}"
    rounded: "{rounded.pill}"
    padding: "12px 26px"
    height: "48px"
  button-on-band-hover:
    backgroundColor: "{colors.on-band-hover}"
  button-ghost-on-band:
    backgroundColor: "transparent"
    textColor: "{colors.paper}"
    rounded: "{rounded.pill}"
    padding: "12px 26px"
    height: "48px"
  card:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.mute}"
    rounded: "{rounded.card}"
    padding: "24px"
  icon-tile:
    backgroundColor: "{colors.category-indigo}"
    textColor: "{colors.paper}"
    rounded: "{rounded.icon-tile}"
    size: "44px"
  nav-pill:
    textColor: "{colors.paper}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: "8px 16px"
  dock-link:
    textColor: "{colors.ink}"
    rounded: "{rounded.pill}"
    padding: "9px 14px"
  dock-link-hover:
    backgroundColor: "{colors.tint}"
    textColor: "{colors.primary}"
  contents-box:
    backgroundColor: "{colors.tint}"
    rounded: "{rounded.card}"
    padding: "20px 24px 20px 44px"
  code-inline:
    backgroundColor: "{colors.tint}"
    typography: "{typography.mono}"
    rounded: "{rounded.code}"
    padding: "2px 6px"
---

# Design System: PaiYo

## Overview

**Creative North Star: "The App, Opened Wide"**

The site is the PaiYo Android app's own look carried to the web, so a visitor coming from the Play listing or from the app sees one product. Every page opens on the app's solid indigo app bar; a white sheet with rounded top corners rises over the bar's foot exactly as the app's screens do; content sits on white cards with a hairline and a soft indigo-tinted shadow; alternate sections sit on a pale indigo tint. Poppins carries everything, at the app's calm, moderate sizes. The tokens are the app's Kit (`Theme.kt`) re-used, not reinterpreted.

The register is plain and trustworthy rather than launch-page loud. One accent (PaiYo indigo) does all the work; colour beyond it appears only in the app's category icon tiles. The site shows the app itself: real screenshots in phone bezels, in strips that run off the window edge so the row reads as more to scroll. The app's floating dock becomes the page's section navigator.

This system replaced the site's undocumented 25 Nov 2026 look (black full-width bands, 104px Poppins headlines, Inter body). That look, and the gradient-hero fintech template, are the anti-references.

**Key Characteristics:**
- Solid indigo app bar at the top of every page, closed by a white sheet with a 28px rounded top.
- White 16px cards, hairline border, soft indigo shadow; tint sections alternate with white.
- Poppins 400/500/600 only; headlines balanced, never above 58px.
- Pills for every action and nav item; indigo on white, white on indigo.
- Category-colour icon tiles carrying drawn SVG icons.
- Phone-bezel screenshots in horizontal strips that bleed to the window edge.
- The app's floating text dock as sticky section navigation.
- Dark mode is the app's: true black page, deep indigo bar, lifted lavender accent.

## Colors

One indigo accent on white and a pale indigo tint, with the app's six category colours confined to icon tiles.

### Primary
- **PaiYo Indigo** (primary): the app bar band, primary buttons, links, list markers, focus rings, the featured privacy card and the closing call-to-action panel. In dark mode the band becomes Midnight Indigo and the accent becomes Lifted Lavender.
- **Pressed Indigo** (primary-deep): hover on indigo buttons; the app's PrimaryDeep.
- **Soft Indigo** (primary-soft): the app's Primary2; used as the first category tile colour.
- **Indigo Mist** (primary-mist): screenshot-strip scrollbar thumb and the placeholder text in an empty phone frame.
- **Band Hover Lavender** (on-band-hover): hover fill of the white pill buttons that sit on indigo.

### Secondary
- **Category tile colours** (category-indigo, category-saffron, category-green, category-mustard, category-rose, category-blue): the background of a 44px icon tile on a feature card, one per card, in the app's category order. They never colour text, borders or sections.

### Neutral
- **Paper** (paper): page background, the rising sheet, cards.
- **Indigo Tint** (tint): alternate home sections, the footer, table header cells, inline code, the guide's contents box, dock-link hover. The app's tint.
- **Heading Graphite** (heading): h1 to h4 and card titles on light surfaces.
- **Ink** (ink): body text; the app's Ink.
- **Muted Slate** (mute): intros, card body copy, captions, footer, notes.
- **Hairline** (hairline): card borders, table rules, list-row rules, horizontal rules.
- **Bezel** (bezel): the phone frame around screenshots (pure black in dark mode).

### Dark mode
Set by `prefers-color-scheme: dark`, overriding the same custom properties: page **True Black** (dark-bg), tint sections **Near Black** (dark-tint), cards **Charcoal Card** (dark-card), band, featured card, CTA panel and dock **Midnight Indigo** (dark-band), accent and links **Lifted Lavender** (dark-accent) with **Pale Lavender** (dark-accent-hover) on hover and Midnight Indigo text on accent buttons, headings dark-heading, body dark-ink, muted dark-mute, borders dark-hairline. Screenshots and the hero phone gain a 1px hairline outline so the black bezel separates from the black page.

### Named Rules
**The One Accent Rule.** PaiYo indigo (lavender in dark) is the only accent. Colour beyond it lives only in category icon tiles.

**The Solid Fill Rule.** Every colour is a flat fill. No decorative gradients anywhere; the one gradient in the build is the mask that fades the dock's right edge on phones, a scroll cue, not a fill.

## Typography

**Display Font:** Poppins (with system-ui, sans-serif)
**Body Font:** Poppins (with system-ui, sans-serif)
**Label/Mono Font:** Poppins 500 for labels; ui-monospace, Cascadia Mono, Menlo, Consolas for inline code

**Character:** One geometric family, as in the app, loaded from Google Fonts at 400, 500 and 600 only. Headings are 600 with slight negative tracking and balanced wrapping; body is 400 with generous 1.65 leading and pretty wrapping.

### Hierarchy
- **Display** (600, clamp(38px, 4.8vw, 58px), 1.08, -0.02em): the home hero line only, white on the band.
- **Page title** (600, clamp(30px, 4.2vw, 44px), 1.15): guide and privacy titles on the band, over the 700px reading column, with a 17px soft-white subline.
- **Headline** (600, clamp(26px, 3.2vw, 36px), 1.2, -0.015em): home section headings, max 760px wide.
- **Reading headline** (600, clamp(22px, 2.6vw, 28px), 1.25): h2 in the guide and privacy text; h3 19px/1.35, h4 16px.
- **Title** (600, 17px, 1.35): card, tile and list-row titles.
- **Lead** (400, 18px, 1.65): hero paragraph, max 540px. Section intros are 17px in Muted Slate, max 620px.
- **Body** (400, 16px, 1.65): running text. Card and row body copy steps down to 15px; tables 14.5px with tabular numerals.
- **Label** (500, 13 to 14px): nav pills (14px), dock links (13px), captions and notes (14px).

### Named Rules
**The Three Weights Rule.** Poppins 400, 500 and 600 only. Nothing heavier, and no second family except monospace for code.

**The Calm Headline Rule.** The largest type anywhere is the 58px hero line. No oversized display type.

## Layout

Content sits in a 1120px wrap (home) or a 700px reading column (guide, privacy), with a 20px gutter on every side. Home sections have 80px vertical padding (60px under 860px) and alternate white and tint. The hero is a two-column grid (1.2fr / 1fr, 48px gap) with copy left and a 280px phone right; under 860px it stacks to one column with a 240px phone, and under 425px the hero buttons go full width.

Card grids use auto-fit columns with a 20px gap: feature tiles at min 300px, privacy cards at min 250px, list rows at min 420px with a 48px column gap. The featured privacy card spans the full row.

Screenshot strips scroll horizontally with x-mandatory snap and extend past the wrap to the right window edge (margin-right of calc(50% - 50vw)), so the cut-off phone signals more. Shots are 220 by 476px (190 by 412px under 425px). In the guide a pair of 200 by 432px shots floats right beside the text from 860px up, and joins the flow below it.

The dock is sticky 16px from the viewport bottom. On home it overlaps the sheet's top edge and takes no space of its own.

### Named Rules
**The Bleed Strip Rule.** Screenshot rows run to the window's right edge; they are never boxed inside the wrap.

## Elevation & Depth

Depth is soft and tinted, never hard. Surfaces lift from the page with a two-layer indigo shadow; screenshots and the hero phone carry heavier neutral shadows because they stand for physical devices. The sheet's rising edge is depth by overlap: it sits 28px up over the band.

### Shadow Vocabulary
- **Card lift** (`box-shadow: 0 1px 2px rgba(54,41,183,.05), 0 6px 28px rgba(54,41,183,.08)`): every card and feature tile. In dark: `0 1px 2px rgba(0,0,0,.6), 0 6px 28px rgba(0,0,0,.5)`.
- **Screenshot drop** (`box-shadow: 0 12px 28px rgba(0,0,0,.16)`): phone-bezel screenshots. In dark: `0 12px 30px rgba(0,0,0,.6)`.
- **Hero phone** (`box-shadow: 0 2px 6px rgba(0,0,0,.22), 0 28px 56px rgba(0,0,0,.3)`): the one hero device.
- **Dock float** (`box-shadow: 0 8px 28px rgba(54,41,183,.16)`): the floating dock, over a 92% white fill with a 12px backdrop blur. In dark: `0 8px 28px rgba(0,0,0,.5)` over Midnight Indigo at 90%.

### Named Rules
**The Soft Indigo Shadow Rule.** Card shadows are diffuse and indigo-tinted. No hard offset shadows.

## Shapes

Rounded throughout, in a short ladder: 6px inline code and focus rings, 8px app icon, 12px category tiles, 16px cards and the contents box, 28px for the sheet's top corners, the CTA panel and screenshot frames, 44px (38px on phones) for the hero phone, and full pills for every button, nav item and the dock. Borders are 1px hairlines; screenshot frames are a 6px bezel border.

### Named Rules
**The Rising Sheet Rule.** Every page's band is closed by a white (black in dark) sheet with 28px rounded top corners, pulled up 28px over it. Square-edged band endings are off-system.

## Components

### Buttons
- **Shape:** full pill (999px), min height 48px, padding 12px 26px, 16px Poppins.
- **Primary:** PaiYo Indigo fill, white text, weight 500; Pressed Indigo on hover. In dark, Lifted Lavender fill with Midnight Indigo text.
- **On the band or CTA panel:** white fill, indigo text, weight 600; Band Hover Lavender on hover. This is the main install action.
- **Ghost on band:** transparent with a 55% white 1px border, white text, weight 500; 12% white fill and solid white border on hover.
- **Focus:** 2px outline in the link colour, 3px offset; white on the band. Transitions are 0.15s on background, colour and border.

### Cards / Containers
- **Corner Style:** 16px.
- **Background:** Paper (Charcoal Card in dark), 1px hairline border, card-lift shadow.
- **Internal Padding:** 24px (reading-page cards 24px 28px).
- **Variants:** the feature tile (icon tile, title, 15px muted body); the privacy card; the featured privacy card, which fills with the band colour, spans the row and sets its title at 22 to 28px white; the CTA panel, a band-coloured block with 28px corners and centred white heading and white pill.

### Category Icon Tile (signature)
A 44px square with 12px corners in one category colour, holding a 24px white SVG icon drawn as inline paths (Material-style filled glyphs as in the app). Sits 18px above the card title. One colour per card, in the app's category order.

### Navigation
- **App bar:** 68px row inside the band; app icon (30px, 8px corners) and "PaiYo" at 20px/600 on the left, then Home / Guide / Privacy as 14px/500 pills in 84% white. Hover and current page get a 14% white fill and full white text.
- **Floating dock (signature):** a pill of 13px/500 text links, 6px padding, 92% white with backdrop blur, indigo hairline border and dock-float shadow. Link hover fills with tint and turns indigo. Under 425px it scrolls horizontally with snap, fades out over its last 44px on the right (a mask) and pads the last link so it can scroll clear.

### Screenshot Frame (signature)
Real app screenshots, top-anchored, in a 6px bezel border with 28px corners and the screenshot-drop shadow, captioned below in 14px muted text centred. The hero variant is a 280px phone (9:19.5) with 9px bezel padding and 44px corners that rises 22px into place over 1.1s on the expo-out ease `cubic-bezier(.16,1,.3,1)`. A missing image hides its slot.

### Reading pages
Guide and privacy text sit in the 700px column on the sheet (44px top padding, 80px bottom). Tables run full column width, scroll sideways when wide, use 1px hairline row rules, tint header cells in 600 heading colour and tabular numerals. Inline code is monospace at 0.86em on tint with 6px corners. The contents list sits in a tint box with 16px corners. List markers take the link colour; italic notes are muted; horizontal rules are hairlines with 40px margins.

### Footer
Tint band, 14px muted text, indigo links, 40px vertical padding aligned to the wrap.

## Do's and Don'ts

### Do:
- **Do** open every page on the solid indigo app bar and close it with the 28px rounded white sheet.
- **Do** take colours from the app's Kit and set them through the custom properties, so dark mode follows automatically.
- **Do** put content on white 16px cards with a hairline and the soft indigo card-lift shadow, and alternate home sections with the #F2F1F9 tint.
- **Do** use pills for every action: indigo on white surfaces, white with indigo text on the band.
- **Do** draw icons as inline SVG on category-colour tiles.
- **Do** show the app through real screenshots in phone bezels, in strips that run to the window edge.
- **Do** keep reading text in the 700px column with hairline tables, tint code and the tint contents box.
- **Do** honour `prefers-reduced-motion`: smooth scrolling, transitions and the phone's rise all switch off.

### Don't:
- **Don't** put a label, kicker or eyebrow above a heading.
- **Don't** use glyph or emoji icons, or icon fonts; icons are drawn SVG.
- **Don't** use gradient fills on backgrounds, buttons, text or cards.
- **Don't** use Inter, or any family besides Poppins (monospace for code only).
- **Don't** bring back the 25 Nov look: black full-width bands and 104px headlines.
- **Don't** add a second accent colour or use category colours outside icon tiles.
- **Don't** use hard offset shadows or heavy borders on cards.
