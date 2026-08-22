# Journey Travel Guide Workflow

Use this reference when producing an illustrated HTML guide from the skill template.

## Route brief

Capture the origin, dates, duration, travelers, must-visit and excluded places, transport constraints, lodging cap, food interests, pace, and accessibility needs. Treat this as the single source of truth for the page, map, day cards, lodging plan, and image list.

## Route configuration

Keep a JSON configuration with these fields:

```json
{
  "title": "Trip title",
  "subtitle": "Dates · duration · travel style",
  "origin": "Starting point",
  "days": [
    {
      "day": 1,
      "base": "Overnight base",
      "route": "Transfer and key stops",
      "image": "assets/day-1.jpg"
    }
  ],
  "stays": [],
  "sources": []
}
```

## Map and imagery

- Use real WGS84 coordinates for the route nodes and preserve geographic relationships.
- Draw a static planning diagram with separate visual treatments for road, rail, and boat legs.
- Give the hero and every day a distinct contextual image; never reuse a day image.
- Avoid readable signs, logos, watermarks, implausible landmarks, and copied map tiles.

## Landmark icon method

Use the destination photograph as the icon's only factual source. Before drawing each map icon, list three to six facts about silhouette, axis, repetition, overlap, light/dark mass, and negative space. Keep the icon readable at card size by retaining one primary mark family and at most two supporting families.

- Jiaxiu Pavilion: raised pavilion roof, arched bridge, and a low river reflection; do not use a generic mountain.
- Huangguoshu: one cliff edge, two to four vertical water bands, and a shallow spray or pool mark.
- Xijiang Qianhu Miao Village: stepped roof clusters, one covered bridge line, and small irregular light marks; avoid drawing many identical houses.
- Libo Xiaoqikong: a seven-arch bridge rhythm, a horizontal water band, and one or two small cascades.
- Qingyan Ancient Town: a gate tower, thick stone wall, and a sloped lane; omit windows and decorative masonry.

Assign each stop a different silhouette and check the final SVG for repeated path groups. The icons are explanatory marks, not miniature illustrations: no text inside them, no logos, no literal photo tracing, and no decorative filler.

## Copy and tone

- Use a warm, companionable Chinese travel voice with sensory details and a calm pace.
- The opening sentence should connect scenery with a way of traveling, for example listening, wandering, eating, resting, or leaving room for weather.
- Avoid workplace and internet-marketing jargon, especially “闭环”, “对齐”, “抓手”, “赋能”, “颗粒度”, “组合拳”, “链路”, “打卡”, and “高人气路线”.
- Replace abstract claims with observable details: river sounds, village lights, mountain mist, a hot breakfast, a shaded lane, or time kept free for an unplanned stop.
- Keep practical information plain and verifiable; lyrical language belongs in introductions and scene descriptions, not in train, ticket, lodging, or safety notes.

## Acceptance checklist

- `index.html`, route config, editable map source, images, and `preview.png` are present.
- Desktop and mobile layouts have no horizontal overflow.
- Every image loads and each day points to a unique image.
- Day count, route order, lodging plan, links, and sources agree with the brief.
- Time-sensitive facts are sourced or explicitly marked for departure-day confirmation.
- The guide remains usable offline and does not claim to have made bookings.
- Hero and day-card copy passes a jargon check and reads naturally aloud.
- Each major route stop has a distinct, source-derived icon that remains legible at map-card scale.

