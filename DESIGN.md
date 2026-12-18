---
name: MySweetSport
description: Company site for MySweetSport; one identification camp, seen from the federation's desk.
colors:
  primary: "oklch(0.527 0.154 150.069)"
  primary-hover: "oklch(0.47 0.14 150.069)"
  primary-foreground: "oklch(0.982 0.018 155.826)"
  primary-text: "oklch(0.48 0.15 150.069)"
  primary-soft: "oklch(0.527 0.154 150.069 / 10%)"
  field-green: "oklch(0.33 0.085 152)"
  field-ink: "oklch(0.985 0.012 155)"
  canvas: "oklch(0.978 0.002 286.32)"
  background: "oklch(1 0 0)"
  card: "oklch(1 0 0)"
  foreground: "oklch(0.141 0.005 285.823)"
  muted: "oklch(0.967 0.001 286.375)"
  muted-foreground: "oklch(0.53 0.016 285.938)"
  subtle: "oklch(0.705 0.015 286.067)"
  border: "oklch(0.92 0.004 286.32)"
  border-strong: "oklch(0.87 0.006 286.32)"
typography:
  display:
    fontFamily: "Outfit Variable, Inter Variable, system-ui, sans-serif"
    fontSize: "clamp(2.5rem, 5.4vw, 4.375rem)"
    fontWeight: 600
    lineHeight: 1.02
    letterSpacing: "-0.04em"
  close:
    fontFamily: "Outfit Variable, Inter Variable, system-ui, sans-serif"
    fontSize: "clamp(2.4rem, 5.6vw, 4.25rem)"
    fontWeight: 600
    lineHeight: 1.02
    letterSpacing: "-0.04em"
  headline:
    fontFamily: "Outfit Variable, Inter Variable, system-ui, sans-serif"
    fontSize: "clamp(1.9rem, 3.4vw, 2.6rem)"
    fontWeight: 600
    lineHeight: 1.05
    letterSpacing: "-0.035em"
  title:
    fontFamily: "Outfit Variable, Inter Variable, system-ui, sans-serif"
    fontSize: "1.5rem"
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: "-0.02em"
  lede:
    fontFamily: "Inter Variable, ui-sans-serif, system-ui, sans-serif"
    fontSize: "1.125rem"
    fontWeight: 400
    lineHeight: 1.6
  body:
    fontFamily: "Inter Variable, ui-sans-serif, system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.5
    fontFeature: "'cv11', 'ss01', 'ss03'"
  label-mono:
    fontFamily: "JetBrains Mono Variable, ui-monospace, Menlo, monospace"
    fontSize: "0.75rem"
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: "0.04em"
  count-mono:
    fontFamily: "JetBrains Mono Variable, ui-monospace, Menlo, monospace"
    fontSize: "1.875rem"
    fontWeight: 600
    lineHeight: 1
    letterSpacing: "-0.03em"
    fontFeature: "'tnum'"
rounded:
  pill: "999px"
  icon: "10px"
  tile: "0.75rem"
  radius: "0.875rem"
  card: "1rem"
  panel: "1.25rem"
spacing:
  gutter: "1.25rem"
  gutter-wide: "2rem"
  section: "clamp(4rem, 9vw, 7rem)"
  stage: "64rem"
  max: "72rem"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.primary-foreground}"
    rounded: "{rounded.pill}"
    padding: "0 1.25rem"
    height: "3rem"
  button-primary-hover:
    backgroundColor: "{colors.primary-hover}"
  button-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.foreground}"
    rounded: "{rounded.pill}"
    padding: "0 1.25rem"
    height: "3rem"
  header-demo:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.primary-foreground}"
    rounded: "{rounded.pill}"
    padding: "0 0.875rem"
    height: "2.25rem"
  booking-panel:
    backgroundColor: "{colors.card}"
    rounded: "{rounded.panel}"
    padding: "clamp(1.5rem, 3vw, 2rem)"
  product-panel:
    backgroundColor: "{colors.card}"
    rounded: "{rounded.panel}"
    padding: "clamp(1.75rem, 4vw, 3rem)"
  product-features:
    backgroundColor: "{colors.muted}"
    padding: "clamp(1.75rem, 4vw, 3rem)"
  step-icon:
    backgroundColor: "{colors.muted}"
    textColor: "{colors.muted-foreground}"
    rounded: "{rounded.icon}"
    size: "2.5rem"
  step-icon-active:
    backgroundColor: "{colors.primary-soft}"
    textColor: "{colors.primary-text}"
---

# Design System: MySweetSport

## Overview

**Creative North Star: "The Camp Desk"**

The site is one identification camp seen from the federation's desk. The material is MySweetSport Talent's own: an off-white canvas with drawing-paper dots, white console panels on hairline rings, zinc text, and a single green that means "live" (a count that moved, a paid pill, the step in focus). The product is shown working, never described in the abstract: the hero is a real capture of the Talent console, and everything below follows the camp's steps from registration to year-round training.

Restraint carries the polish. Headings are Outfit set tight; body is Inter; JetBrains Mono appears only where a machine would print something (counts, dates, phase labels, URLs). Surfaces are flat white on a tinted canvas, separated by 1px rings rather than heavy shadows. The page ends on one full deep-green field, the only place colour floods a surface. Light and dark themes are both first-class; every token is a `light-dark()` pair.

The system rejects the split hero with a static device shot, rows of equal feature cards, eyebrow labels over headings, numbered section markers, and invented proof.

**Key Characteristics:**
- Talent's material: canvas, white panels, hairline rings, zinc.
- One green, reserved for live state and the primary action.
- Mono only for counts, dates, phase labels and URLs.
- Product shown as it is: real captures of Talent and Go, never drawn mockups.
- Closes on a deep-green field with the demo booking.

## Colors

Zinc neutrals on a just-off-white canvas, with one green that marks what is live; every value is a `light-dark()` pair defined in `src/styles/global.css` (frontmatter lists the light side).

### Primary
- **Talent Green** (oklch(0.527 0.154 150.069); dark oklch(0.448 0.119 151.328)): filled primary buttons (only for Book a demo, anywhere on the page), the header Book a demo pill.
- **Live Green text** (oklch(0.5 0.154 150.069); dark oklch(0.78 0.19 150)): green used as text or icon (active step phase, feature checks, text-link arrows), tuned per theme for AA contrast.
- **Green Wash** (10% green on light, 14% on dark): the soft fill behind a lit step icon, the news category chip.
- **Field Green** (oklch(0.33 0.085 152)) with **Field Ink** (oklch(0.985 0.012 155)): the contact close only, a full-bleed field with a lighter green glow at its top-right.

### Neutral
- **Canvas** (oklch(0.978 0.002 286.32); dark zinc-950): page ground.
- **Card / Background** (white; dark oklch(0.21 0.006 285.885) for cards): panels, the trust band, the console.
- **Ink** (zinc-950; dark oklch(0.985 0 0)): headings and body.
- **Muted** (oklch(0.967 0.001 286.375)) and **Muted Ink** (oklch(0.53 0.016 285.938)): feature columns, icon tiles; ledes and secondary copy.
- **Hairline** (oklch(0.92 0.004 286.32); dark white 10%) and **Hairline Strong** (oklch(0.87 0.006 286.32); dark white 18%): section rules, row dividers, the rail line.

### Named Rules
**The Live Green Rule.** Green means live or actionable: the primary button, a count or step that is current, a paid pill, a check. It never decorates a heading, a border or a background band (the contact field is the single exception).

**The One Field Rule.** Only one surface on a page floods with colour: the deep-green contact close. Every other section is canvas, white or muted.

## Typography

**Display Font:** Outfit Variable (fallback Inter Variable, system-ui), geometric and tight at large sizes.
**Body Font:** Inter Variable (fallback system-ui) with `cv11`, `ss01`, `ss03`.
**Label/Mono Font:** JetBrains Mono Variable (fallback ui-monospace), for what a system prints.

### Hierarchy
- **Display** (600, clamp(2.5rem, 5.4vw, 4.375rem), 1.02, -0.04em, max 21ch): the hero headline only, centered.
- **Close** (600, clamp(2.4rem, 5.6vw, 4.25rem), -0.04em, max 14ch): the contact heading on the green field.
- **Headline** (600, clamp(1.9rem, 3.4vw, 2.6rem), 1.05, -0.035em): section h2 and product taglines (taglines at 1.08, max 22ch).
- **Title** (600, 1.5rem, 1.15, -0.02em): step names, product names; the trust h2 also sits at this size.
- **Lede** (400, 1.125rem, 1.55 to 1.6, muted ink, 26 to 36rem measure): section intros, step and product descriptions.
- **Body** (400, 1rem, 1.5): everything else; feature lists and links at 0.9375rem.
- **Label Mono** (500, 0.75rem, 0.02 to 0.04em): rail phase indices, step phases.

### Named Rules
**The Printed Mono Rule.** JetBrains Mono is reserved for counts, dates, phase labels and URLs. Prose, headings, buttons and labels above headings are never mono.

**The No Eyebrow Rule.** A heading stands on its own: no small caps label, kicker or section number above it.

## Layout

Content sits in a `.wrap` of max 72rem with a 1.25rem gutter (2rem from 640px). Sections breathe at clamp(4rem, 9vw, 7rem) vertical padding and are divided by a single 1px top hairline; the trust band is tighter (clamp(2.5rem, 5vw, 3.5rem)) on white between two hairlines. The hero runs up under the see-through 60px header (margin-top -60px) and is centered; its stage (console and phase rail) is capped at 64rem.

Two-column sections use asymmetric grids, never halves: steps and about at 0.85fr / 1.15fr with a sticky head (top 7rem), trust at 0.9fr / 1.1fr, product panels at 1.25fr / 0.75fr, contact at 1fr / 1fr aligned to the bottom. Columns collapse to one at 860px (steps, products) or 760px (trust, about, contact). The hero is one centred column: headline, a balanced lede (max 38rem), then the two buttons. Under 640px the console capture switches to Talent's own mobile layout. The Go phone hides under 940px.

## Elevation & Depth

Mostly flat with tonal layering: canvas under white panels, panels outlined by a 1px ring (`0 0 0 1px var(--ring-card)`) rather than a border. Shadows are soft and long, used only on things that represent a floating product surface.

**Shadow Vocabulary**
- **Card** (`0 0 0 1px var(--ring-card), 0 1px 2px var(--shadow-soft), 0 14px 36px -18px var(--shadow-deep)`): product panels.
- **Stage** (`0 0 0 1px var(--ring-card), 0 2px 4px var(--shadow-soft), 0 40px 80px -40px var(--shadow-deep)`): the hero console.
- **Popover** (`0 1px 2px var(--shadow-soft), 0 12px 32px -8px var(--shadow-deep)`): the theme menu.

**The Ring Not Border Rule.** Panels are outlined with a 1px ring shadow so the edge stays crisp in both themes; borders are for internal dividers.

## Shapes

Soft and consistent. Every button and header control is a full pill (999px). Panels round at 1rem (console) to 1.25rem (product panels); inner tiles (stats, tables) at 0.75rem; icon tiles at 10px; logo boxes at 12px. Dots are true circles (9px rail dots, all neutral). The hero ground is a 22px dot grid fading out below the fold, with a soft green glow behind the console.

## Components

### Buttons
Talent's pill buttons, quiet and confident.
- **Primary** (Talent Green fill, green-50 text, 3rem tall, 0 1.25rem, 500 at 0.9375rem): Book a demo. Hover darkens to primary-hover; active nudges down 1px.
- **Ghost** (1px hairline, frosted: 55% page-colour fill over a 10px backdrop blur, so the hero dots never show through): secondary actions (See products) and every way into a product (Sign in to the console, Open the web app). Green is reserved for booking a demo. Hover lays a 60% input tint over the frost and strengthens the border. No ancestor may keep a filter (the hero entrance animates with `backwards`, not `both`), or the blur loses the dots behind it.
- **Header Book a demo** (2.25rem pill, green fill): one demo button on screen at a time. On the home page it starts hidden (out of the flow, so the header has no hole) and fades in once the hero's own Book a demo scrolls under the header, then steps aside again while the contact panel's is on screen; on other pages it is always there. Shortens its label under 420px while keeping the long one for screen readers.
- **Product panels**: Talent leads with a green Book a demo (CMS `demo: true`), then its sign-in link as a ghost; Go leads with the App Store badge, then its web app as a ghost.
- **Demo note** (step--1, muted): one line under the hero buttons and in the contact close saying what the demo is (CMS `hero.demoNote`); only facts the team has confirmed.
- **Text link** (500, underline in hairline-strong at 5px offset, green arrow): underline turns green and the arrow slides 3px on hover.
- **Arrows**: every button arrow slides 3px on hover.
- **Hero Book a demo sweep** (Bencho Pro sweep button): the hero's primary button has no arrow. Four glows in the brand green's neighbours (lime, mint, teal, pale green, 45%) parked round its edge show through a turning conic mask, with a thin bright line riding the 2px rim behind it, both turned by one registered `--swb-turn` angle in a 4.5s lap that loops continuously. Hover shrinks it to 0.98 and keeps the green (the colours stay with the sweep). Stopped under reduced motion. The line runs mint to near-white to lime, so the sweep stays inside the single green. The glows are half-height ellipses fading by 55%, so they hug the rim and the label never drops under 4.5:1 (measured over a full lap: 4.72:1 light, 6.72:1 dark).
- **Focus**: a solid 2px foreground outline at 2px offset on everything (near-white inside the green close).
- **Touch**: on coarse pointers, header controls and the theme button grow to 2.75rem and footer links get 0.75rem vertical padding, so every target is at least 44px.

### Navigation
A sticky 60px header, transparent over the hero, becoming 80% canvas with a 12px blur and a bottom hairline once scrolled. Links are muted pills (2.25rem) that fill with muted on hover. Language switch, theme menu and Book a demo sit at the right. Under 760px Solutions drops; under 520px News drops too, so Products always stays; under 420px the language switch is its icon only. The language switch keeps the section you are reading (section ids are the same in both languages). Without scripts the header's Book a demo always shows.

### Live Console (signature)
A real capture of the Talent console's Tableau de bord in a window frame whose title bar holds only the three window dots, so the capture reads as the app itself. It is shot from a local Talent run on its seed data, so every athlete, camp and amount is fictional; never capture production, which holds real athletes, many of them minors. One capture per language and theme (1440×860 at 2x), swapped by the page theme; up to 940px, Talent's own mobile layout shown as it looks scrolled (its header bar over the tabs and the first two cards, 400×529) in a window capped at 26rem, with a one-line link to Go under it in place of the phone. The Go phone shows a real simulator capture (the Go repo's store-screenshots/ui/training-reveal.png, English UI) and hangs off the console's bottom-right corner, never past the viewport; the stage reserves 3.5rem under itself so the steps rail clears it. Nothing on the stage is drawn or animated except its entrance. How to refresh the captures is in the comment at the top of HeroDevices.astro.

### Phase Rail
A dimension line under the console: a strong hairline with a neutral 9px dot per step (none is lit: nothing on the hero is "current"). The mono label gives the phase and, when the step has one, the product that does it (Before camp · Talent). Each item links to its step below. When it comes into view (never before ~1.2s after load) the line draws left to right and the items rise in, 90ms apart.

### Steps List
The solutions as the camp's sequence: rows split by hairlines, a 2.5rem icon tile, a title with a right-aligned mono phase, a lede, and, when the step is done in a product, an "In Talent" text link to that product's panel. Phase and product are CMS fields per step. The step crossing mid-screen (or targeted by the URL) is lit: icon tile on green wash, phase in live green. A 1px line runs down the icon tiles and fills green to the lit step (0.7s expo); passed steps keep a green ring. Product panels' feature checks draw in, 80ms apart, as each panel arrives.

### Hero Entrance and Paper
The one authored sequence: the headline rises a word at a time out of an 8px blur (0.9s expo, 60ms apart), then the lede and buttons, then the console (rise and 0.97 scale, no blur). The hero's 22px drawing-paper dots are a canvas for fine pointers: dots within 110px lean slightly toward the pointer on damped springs, grow a little and darken in zinc (never green, and always lighter than body text), then spring back. The loop sleeps when idle or off screen. Touch and reduced motion keep the static CSS dots; reduced motion skips the whole entrance.

### Product Panels
One wide panel per product, never a card grid: story on the left (app icon, name, audience, headline-size tagline, description, actions pushed to the bottom) and features on the right on a muted column with a hairline left edge, each feature a green check and hairline-separated row.

### Trust Band
White band between hairlines: a title-size heading and lede left, client logos right on white 3.5rem boxes (white in both themes so any logo reads).

### Contact Close
The page's last section: deep Field Green with a lighter radial glow at top-right and the hero's 22px drawing-paper dots in white 14%, strongest behind the panel and gone before the heading. Left, the Close-size heading over one line of field-muted copy; right (under it below 860px), a 26rem booking panel on the page's own material: a Talent panel in the theme's card colour with a white-12% ring and a deep green shadow, holding the demo note, a full-width primary Book a demo, and, over a hairline, the email address as a text link. One action, no second button: the address is the way to write.

## Do's and Don'ts

### Do:
- **Do** keep every colour a `light-dark()` pair and check both themes.
- **Do** reserve Talent Green (oklch(0.527 0.154 150.069)) for the primary action and live state; use primary-text for green text.
- **Do** outline panels with the 1px ring shadow and separate rows with hairlines.
- **Do** set headings in Outfit 600 with negative tracking (-0.04em display, -0.035em headline, -0.02em title).
- **Do** use JetBrains Mono only for counts, dates, phase labels and URLs.
- **Do** show the product working, on fictional seed data only.
- **Do** close each long page on the Field Green contact section with Book a demo.

### Don't:
- **Don't** put eyebrows, kickers or section numbers above headings.
- **Don't** lay products or features out as a row of equal cards.
- **Don't** flood any section other than the contact close with colour.
- **Don't** use mono for prose, buttons or headings.
- **Don't** invent figures, testimonials or logos; an empty slot beats a made-up number.
- **Don't** add a second accent hue in the site's own UI (the console capture shows Talent's own colours).
