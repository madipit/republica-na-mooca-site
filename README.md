# República na Mooca — Landing Pages

**Context:** B2B commercial professional (not a developer) using AI as a copilot to build real business tools. República na Mooca is a shared-housing business in São Paulo, managed remotely from Madrid — real revenue, real tenants, real churn, not a personal side project.

> A companion project — a full furniture/room planner for this same property — lives in a separate repo: [`republica-furniture-planner`](../republica-furniture-planner).

## The problem
Converting website visitors into tenants without being physically present to show rooms, while managing the property entirely remotely from another country.

## Who it's for
Prospective tenants — general public and university students specifically — landing on the site from Google Ads.

## The solution
Two static, self-contained HTML landing pages (no backend, no build step):

- **`index.html`** — main landing page. Google Ads conversion tracking, a floating WhatsApp CTA, and a live rent calculator (slider-driven cost comparison vs. a standalone kitnet).
- **`universitarios.html`** — landing page segment targeted at university students, with a touch/drag image carousel of nearby universities (Mackenzie, PUC, São Judas, Anhembi Morumbi) and the same rent calculator logic.

## Architecture
```
Static HTML (no CMS, no backend)
   │
   ├── index.html            → landing + Google Ads gtag + WhatsApp CTA + rent calculator (vanilla JS)
   └── universitarios.html   → landing (student segment) + image carousel (vanilla JS, touch/drag)

imgs/
   ├── (7 real photos: universities + property images)
   ├── extracted/            → images originally inlined as base64 in index.html, extracted to files
   └── extracted-univ/       → images originally inlined as base64 in universitarios.html, extracted to files
```
Both landing pages originally embedded all images as base64 inside the HTML (~2.4MB and ~840KB respectively). They were extracted to separate image files for this repo — page weight and repo size drop by ~95% with no visual difference.

## Stack
Vanilla HTML/CSS/JS · Google Ads gtag.js conversion tracking · no framework, no build tool, no dependencies

## Time to build
Built iteratively over several sessions with Claude as a development copilot; the base64-to-file image extraction and this README were done in a single follow-up session.

## Result
Live landing pages driving Google Ads traffic for a real shared-housing business in São Paulo, managed entirely remotely from Madrid.

## How to use
1. These are static files — any web server (or even opening the file directly) will render them
2. Update the WhatsApp number (`34600000000` is a placeholder in this repo) to your own
3. A property walkthrough video (`tour.mp4`, ~8MB) exists on the production server but is not included in this repo due to size — swap in your own or link externally.

## Roadmap
- [ ] Extract rent-calculator constants (base costs, comparison values) into a config block for easier updates
- [ ] Consider lazy-loading the image carousel on `universitarios.html` for faster first paint

---
*Built with Claude as a development copilot.*
