---
name: journey-travel-guide
description: Create or adapt a polished, map-led HTML travel guide from a route brief, including verified transport logic, an original static route map, unique day-by-day imagery, local food, lodging budgets, and responsive QA. Use for multi-day itinerary websites or illustrated route guides; do not use for a short text-only itinerary.
---

# Journey Travel Guide

Turn a user's route requirements into a complete, offline-friendly illustrated HTML travel guide. Use the retained Wannan guide as the visual and structural reference, while replacing all destination-specific facts and imagery.

## Required preparation

Read [references/workflow.md](references/workflow.md) before building. It contains the reusable master prompt, route schema, image prompt, mapping method, and acceptance checklist.

Start from `assets/template-site/`; copy it into a new route-specific working directory and adapt the existing HTML and map source. Do not modify the retained template in place.

## Workflow

1. Resolve the trip brief: origin, dates, duration, must-visit and excluded places, transport constraints, lodging cap, food interests, pace, and companions. Make reasonable assumptions only when they do not materially change the route.
2. Research time-sensitive facts when dates or current operations matter. Prefer official railway, attraction, transport, and tourism sources. Distinguish verified facts from estimates and mark information that needs departure-day confirmation.
3. Build the route geographically before writing prose. Minimize backtracking, hotel changes, and luggage transfers. Give each day one core experience and a realistic transport plan.
4. Fill a route config based on `assets/template-site/travel-route.example.json`; use it as the shared source of truth for the day cards, map nodes, lodging plan, and image list.
5. Redraw the static route map from real WGS84 positions. Preserve north/south and east/west relationships, use distinct road/rail/boat line styles, and pair each major stop with a landmark or scenery icon. Google Maps may inform point relationships, but do not copy map tiles. Label the result as a planning diagram, not real-time navigation.
6. Create a different contextual landscape image for the hero and each day. Use the prompt template in the workflow reference. Never reuse one image for two days; verify both filenames and visual subjects.
7. Adapt the supplied editorial layout: hero, sticky navigation, route overview, static map, alternating day cards, food feature, lodging budget cards, preparation checklist, and sources. Preserve the cream-paper, forest-green, restrained-gold visual system unless the user requests a different direction.
8. Render and verify at approximately 1280 px and 390 px widths. Require all images to load, no horizontal overflow, no browser errors, correct day count, working links, unique day-image sources, and an updated full-page `preview.png`.

## Factual and design constraints

- Do not invent train numbers, opening hours, boat departures, prices, or hotel availability.
- Express lodging as a suitable area, expected price band, and selection criteria unless live availability has been checked.
- Keep route prose specific and useful, not promotional filler.
- Generated images must contain no readable signs, logos, watermarks, modern advertisements, or implausible landmarks.
- Keep a high-resolution editable map source alongside the exported map image.
- Save all final assets inside the route project. A local HTML deliverable is the default; publish or deploy only when explicitly requested.

## Deliverables

- `index.html`
- `assets/` with hero, unique day images, food image, and route-map image
- editable map source
- route configuration JSON
- full-page `preview.png`
