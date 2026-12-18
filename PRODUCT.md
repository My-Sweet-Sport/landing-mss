# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Primary: decision-makers at volleyball federations, clubs and programs (technical directors, high-performance staff, program managers) evaluating tools for athlete development and identification camps. Their job on this site: understand what MySweetSport does, trust it, and book a demo.

Secondary: athletes, teams and coaches who want to try MySweetSport Go (web app or App Store).

## Product Purpose

mysweetsport.com is the company site for MySweetSport, a Québec sports-technology company. It presents who the company is, its solutions, and its two products, links to them, carries news and client logos, and turns federation and club interest into demo bookings (cal.com) or email.

## Positioning

Volleyball-specific tools built from real match situations: MySweetSport Go trains game reading on real match footage paused at the decisive moment (the athlete calls the zone), and MySweetSport Talent runs identification camps end to end (bilingual public registration, online payment with TPS/TVQ receipts, parental consent, athlete records, staff console). One company covers the path from player to federation.

## Operating Context

Visitors arrive from federation partnerships, word of mouth and the App Store listing. Federations compare tools for camps and selection; coaches look for training they can run in a few minutes on mobile.

## Capabilities and Constraints

- Astro static site on GitHub Pages; content edited by non-developers in Pages CMS (`.pages.yml`, `src/content/`). Every visible text must stay CMS-driven where it is today.
- Bilingual: French at `/`, English at `/en/`; every field has fr and en, falling back to the other language.
- Products: MySweetSport Go (app.mysweetsport.com, iOS App Store) and MySweetSport Talent (talent.mysweetsport.com).
- Solutions: game-reading training, registration management, talent detection in selection (psych tests, eye tracking), performance data.
- `/privacy` URL must stay (linked from the App Store listing).

## Brand Commitments

- MySweetSport logo (`public/brand/`), the green primary, Outfit headings, Inter text, JetBrains Mono labels, zinc neutrals: shared with MySweetSport Talent and kept. Light and dark themes with the header theme menu.
- Voice: plain, direct, concrete; French first (Québec).

## Evidence on Hand

- Partnership with Volleyball Québec (`src/content/clients/volleyball-quebec.json`, news post 2026-11-11).
- The two products and their feature lists (`src/content/products/`).
- No figures, testimonials or case studies yet: do not invent any. The CMS `about.facts` field exists for real stats the team will add later.
- The hero shows real captures: Talent's dashboard from a local run on its seed data (fictional athletes and amounts), and a Go simulator screenshot. Never capture production Talent.

## Product Principles

1. Federations decide: lead with what an organization gets and a clear path to a demo.
2. Show the product working rather than describing it.
3. Real proof only; an empty slot beats an invented number.
4. Editors stay in control: layout adapts to whatever the CMS holds (1 client or 20, 0 facts or 4).
5. Bilingual parity: French and English read equally well.

## Accessibility & Inclusion

WCAG 2.1 AA contrast in both themes, keyboard access, reduced-motion respected.
