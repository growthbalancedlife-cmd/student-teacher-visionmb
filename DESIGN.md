---
name: "The Student & The Teacher"
description: "A tactile editorial learning house for reflective practice and shared inquiry"
colors:
  neutral-bg: "#F8F6F1"
  neutral-surface: "#F0EDE6"
  neutral-ink: "#24231F"
  neutral-slate: "#77756F"
  terracotta: "#B86B4B"
  ochre: "#C49A45"
  hairline: "rgba(119, 117, 111, 0.24)"
  hairline-strong: "rgba(119, 117, 111, 0.42)"
typography:
  display:
    fontFamily: "Cormorant Garamond, Georgia, serif"
    fontSize: "clamp(2.65rem, 6vw, 4.75rem)"
    fontWeight: 500
    lineHeight: 1.06
    letterSpacing: "-0.015em"
  headline:
    fontFamily: "Cormorant Garamond, Georgia, serif"
    fontSize: "clamp(2rem, 4vw, 3.1rem)"
    fontWeight: 500
    lineHeight: 1.12
  title:
    fontFamily: "Cormorant Garamond, Georgia, serif"
    fontSize: "1.45rem"
    fontWeight: 500
    lineHeight: 1.2
  body:
    fontFamily: "DM Sans, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.7
  label:
    fontFamily: "DM Sans, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: "0.72rem"
    fontWeight: 600
    lineHeight: 1.7
    letterSpacing: "0.18em"
rounded:
  hairline: "2px"
spacing:
  sm: "8px"
  md: "16px"
  lg: "24px"
  xl: "48px"
components:
  button-primary:
    backgroundColor: "{colors.neutral-ink}"
    textColor: "{colors.neutral-bg}"
    rounded: "{rounded.hairline}"
    padding: "0.85rem 1.65rem"
  button-primary-hover:
    backgroundColor: "{colors.terracotta}"
    textColor: "{colors.neutral-bg}"
    rounded: "{rounded.hairline}"
  button-secondary:
    backgroundColor: "transparent"
    textColor: "{colors.neutral-ink}"
    rounded: "{rounded.hairline}"
    padding: "0.85rem 1.65rem"
  nav-outline:
    backgroundColor: "transparent"
    textColor: "{colors.neutral-ink}"
    rounded: "{rounded.hairline}"
    padding: "0.55rem 1.15rem"
  text-field:
    backgroundColor: "{colors.neutral-bg}"
    textColor: "{colors.neutral-ink}"
    rounded: "{rounded.hairline}"
    padding: "0.85rem 1rem"
  card:
    backgroundColor: "{colors.neutral-bg}"
    textColor: "{colors.neutral-ink}"
    rounded: "0px"
---

# Design System: The Student & The Teacher

## Overview

**Creative North Star: "The Learning House"**

The system is a warm editorial house for equal student-and-teacher posture. Its authority comes from printed hierarchy, fine registration rules, open reading space, and tactile paper surfaces rather than glossy effects or visual spectacle.

The page is quiet but structured: serif display typography carries the contemplative voice, while compact sans-serif labels mark navigation and action. Repeated border lines, stepped bands, booklike cards, and ochre/terracotta accents give the experience craft without theatrical ornament. Depth is conveyed through paper tone and boundaries, not heavy elevation.

**Key Characteristics:**
- Warm unbleached paper with a book-cloth charcoal voice
- Cormorant Garamond editorial display and DM Sans functional text
- Fine hairlines, 2px button geometry, and square or nearly square surfaces
- Terracotta for active emphasis; ochre and slate for secondary registration
- A staged reading path from shared philosophy to practice and conversation

## Colors

The palette uses warm paper neutrals as the field, charcoal for text and primary actions, terracotta for lived emphasis, ochre for ceremonial detail, and slate for quieter classification.

### Primary
- **Terracotta**: The main active accent. It colors the hero italic emphasis, primary hover state, stepped divider, active tabs, and fine link rules.

### Secondary
- **Ochre**: A restrained ceremonial accent for star-like marks, labels, paper-colophon details, and selected dividers.

### Neutral
- **Warm White**: The principal light-theme page and surface field.
- **Warm Alabaster**: The secondary surface for ribbons, bands, cards, and grounded practice panels.
- **Book-Cloth Charcoal**: The primary text, dark surface, and solid button state.
- **Muted Slate**: Supporting text, quiet labels, and fine icon detail; the source's `deep-sage` token resolves to this stone-gray value rather than a green.
- **Hairline**: The recurring light boundary.
- **Strong Hairline**: The stronger border used for fields, cards, and modal panels.

### Named Rules
**The Ink-and-Paper Rule.** Keep large areas in warm white or alabaster and reserve charcoal for text, primary surfaces, and structural emphasis.

**The Accent Restraint Rule.** Terracotta and ochre mark meaning, state, and small signature details; they do not become ambient page backgrounds.

## Typography

**Display Font:** Cormorant Garamond (with Georgia and serif fallbacks)

**Body Font:** DM Sans (with the system sans-serif stack)

**Label/Mono Font:** DM Sans is also used for all functional labels; no monospace family is established.

**Character:** Cormorant Garamond gives the system an unhurried, literary voice, while DM Sans keeps controls, metadata, and utility text direct and legible.

### Hierarchy
- **Display** (500, clamp(2.65rem, 6vw, 4.75rem), 1.06): The principal hero message and feature statements.
- **Headline** (500, clamp(2rem, 4vw, 3.1rem), 1.12): Section titles.
- **Title** (500, 1.45rem, 1.2): Card and subfeature titles.
- **Body** (400, 16px base, 1.7): Global reading text, with muted variants at 1.02rem and 1.75 line-height.
- **Label** (600, 0.72rem, 1.7, 0.18em tracking): Eyebrows and uppercase section tags.

### Named Rules
**The Literary Voice Rule.** Long-form statements use Cormorant Garamond for editorial headings and remain in DM Sans for body and operational copy.

**The Compact Registration Rule.** Functional labels stay compact, uppercase, and widely tracked rather than growing into decorative headings.

## Layout

The layout is an editorial, single-centered reading column with a 1180px maximum width and 24px mobile shell padding. At 1024px, desktop shells add 56px padding and left/right hairline registration rules. The sticky navigation is 76px tall, desktop links appear at 1200px, and the mobile drawer supplies the under-1200px navigation.

Repeated responsive transitions include 680px for two-column libraries, 768px for philosophy and two-column forms, 820px for footer and learning-arc details, 960px for the practice studio, and 1024px for three-column library cards and ecosystem columns. The 1180px maximum and 24px-to-56px shell growth keep reading lanes narrow and intentional.

Spacing is rhythmically modular but not backed by a complete CSS spacing scale: 8px, 16px, 24px, and 48px appear as durable practical increments, while several interior values are component-local. Major sections use clamp-based vertical padding from roughly 4rem to 6.5rem.

## Elevation & Depth

The system is flat or edge-defined: no shadow vocabulary is established, and the source explicitly targets zero heavy shadows. Depth comes from warm/alabaster tonal shifts, 1px hairlines, nested frames, registration lines, and backdrop blur in the sticky header.

**The Tonal-Depth Rule.** Separate levels with paper color and borders before considering any simulated shadow.

## Shapes

Corners are restrained. Controls use 2px radii, the wisdom card and work cards remain square or effectively square, and pictorial frames use thin straight borders. Circular geometry is reserved for the brand seal and emblem-inspired linework.

Repeated form silhouettes use 1px borders, 2px accent rules, stepped architectural bands, nested card frames, and fine-lined work-cover diagrams. The visual language is printed matter and book-cloth craft rather than app-like pills or soft containers.

**The Printed-Edge Rule.** Prefer hairlines, straight edges, and paper-like boundaries over rounded surfaces, large shadows, or glossy depth.

## Components

### Buttons
- **Shape:** Compact rectangular controls with a 2px corner radius.
- **Primary:** Book-cloth charcoal background, warm-white text, 0.85rem 1.65rem padding, uppercase 0.85rem DM Sans text, and 0.06em tracking.
- **Hover / Focus:** Primary buttons move to terracotta on hover; every interactive control receives a 2px terracotta focus outline with 3px offset.
- **Secondary:** Transparent or warm-white surface, charcoal text, strong hairline border, and alabaster hover fill.
- **Navigation:** Outline controls use charcoal strokes, 0.55rem 1.15rem padding, and 0.76rem type; hover reverses to charcoal fill and warm-white text.

### Cards / Containers
- **Corner Style:** Square, with no rounded card geometry.
- **Background:** Warm white for work cards and operational panels; warm alabaster for practice and alternate surfaces.
- **Shadow Strategy:** Flat by default; separation comes from hairlines and tonal shifts.
- **Border:** 1px hairline, with strong hairline for the wisdom card and modal.

### Inputs / Fields
- **Style:** Warm-white background, strong hairline border, 2px radius, 0.85rem 1rem padding, DM Sans text.
- **Reflection Pad:** A taller 150px minimum textarea, 1.7 line-height, and muted-slate placeholder copy.
- **Focus:** Terracotta 2px outline with 2px offset.

### Navigation
- **Style:** Sticky, translucent warm-white header with 10px backdrop blur and a 76px height.
- **Desktop:** Brand lockup, uppercase muted links, and the outline action appear at 1200px.
- **Mobile:** Brand and theme/menu controls compress below 520px; the 42px controls become 36px and a full-width drawer exposes links.
- **Theme:** Light and dark are reversed through CSS custom-property assignments; the same focus, border, and active semantics remain.

### Wisdom Card
- **Shape:** 2:3 portrait card with square corners and a 14px terracotta top bar.
- **Front:** Warm-white face, fine registration inner frame, serif title, slate/ochre metadata, and alabaster daily-practice box.
- **Back:** Alabaster double-frame with ochre, slate, and terracotta corner ticks and the circular brand seal.
- **Interaction:** Front/back and card-drawing states use a 220ms or 160ms opacity fade and are not spatially transformed.

### Tabs and Filters
- **Learning Arc:** Horizontally scrollable, compact uppercase tab labels with terracotta underline and warm-white selected surface.
- **Library:** Underlined filter labels switch color and gain a terracotta 2px indicator on the active item.

## Do's and Don'ts

### Do:
- **Do** use warm white, alabaster, and charcoal as the dominant paper-and-ink field.
- **Do** use Cormorant Garamond for contemplative headings and DM Sans for labels and controls.
- **Do** retain fine 1px hairlines and the 2px terracotta or charcoal functional accents.
- **Do** let the 76px sticky navigation, 1180px shell, and staged section breaks control page rhythm.
- **Do** preserve visible 2px terracotta focus outlines and reduced-motion behavior.

### Don't:
- **Don't** introduce large shadows or glossy elevated surfaces.
- **Don't** replace straight printed edges with pill-shaped cards or highly rounded controls.
- **Don't** use the terracotta or ochre accents as broad page backgrounds.
- **Don't** canonize isolated margin, padding, or font-size values that do not recur across components or sections.
