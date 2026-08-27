# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Static single-file HTML/CSS/JS (`index.html`), no build step, deployed via GitHub Pages. Existing constraint, not an open decision — future work must stay within one file unless the user explicitly asks to change the deploy model.

## Users

Two families (יוסובוביץ ופליגל) going on a Mediterranean cruise together, departing Barcelona 4/7/2027 on Royal Caribbean's Legend of the Seas. The site is used **mainly on phones, during the trip itself** — as a pocket reference for the itinerary, ship logistics, and daily decisions — not primarily browsed on desktop beforehand.

## Product Purpose

A single source of truth for this specific cruise: itinerary, ship layout, what's included vs. paid extras (with an interactive add-on cost calculator), port activities, arrival logistics, hotel info, a pre-trip checklist (persisted via localStorage), and practical info. Success = both families can open it on a phone mid-trip and immediately find the answer they need.

## Positioning

Not a generic travel blog or cruise-line brochure — it's built exactly around this sailing's real dates, ship, ports, and the two families' own plans. Content is specific and current, not templated advice.

## Operating Context

Used before departure for planning (checklist, add-on budgeting) and during the trip itself for day-to-day reference (which port today, what's free vs. paid, hotel/flight details). Primary device is mobile, used one-handed, often with limited attention (in transit, in a cabin, in port).

## Capabilities and Constraints

- 10 tabs: מסלול, הספינה, סיפונים, בחינם, בתשלום (עם מחשבון תוספות אינטראקטיבי), בנמלים, הגעה לנמל, מלונות, צ'ק-ליסט (localStorage), מידע מעשי.
- Hebrew, RTL.
- **No real photography available** (no ship photos, no port photos, no family photos) — visual design must rely on illustration/graphic treatment rather than real imagery.
- Barcelona hotel not yet booked — page-hotels and the disclaimer-bar on the trip tab currently reflect this as unconfirmed; future content updates (not this visual pass) will replace it once booked.

## Evidence on Hand

- `README.md` describes site structure and update workflow.
- No photos, no logos beyond cruise-line/ship name references, no testimonials — nothing to fabricate here.

## Product Principles

1. Mobile-first, one-handed, in-the-moment usability beats desktop polish.
2. Content must stay factually accurate to the real booking — never invent confirmed details (e.g. hotel) that aren't confirmed yet.
3. Built for two specific families' actual trip, not a generic cruise-info template.
4. Single-file simplicity is a deliberate constraint, not a limitation to work around.
