# OneTrac — Two hero designs

- `index.html`: design review and selection page.
- `design1.html`: latest V3 Light Workflow Hero with enlarged Section 02/03 side content.
- `design2.html`: original V3 3D Orbit Hero, based on the user's `OneTrac-Premium-Enterprise-V3-Refined-Colors(3).html`.
- `assets/`: selector preview images and favicon.
- `vercel.json`: clean URLs on Vercel.

## Local preview
Extract the ZIP. Open `index.html` in a browser, or run `python -m http.server 8000` in this folder and open `http://localhost:8000/`.

## Vercel
Push the extracted folder contents to a repository and import it into Vercel as an Other/static project. No build command or dependencies are needed. Serve the project root. Routes: `/`, `/design1`, `/design2`. HTML links are also retained for local preview; Vercel clean URLs redirect them to extensionless paths.

## Scope
Both HTML documents received the same scoped CSS refinement for Why OneTrac and Sophia AI. Hero markup, all other section markup and JavaScript are unchanged. The ten non-hero sections, global navigation and footer markup match. The workflow version has its own hero CSS and animation logic, including the hero-to-section-2 handoff. No live backend has been added; the original demo form remains a frontend preview.

## Side content update
Enlarged section 02/03 supporting titles, descriptions, labels and icons; balanced desktop columns, compact responsive status styles.

### Section 02/03 readability update
Enlarged central cards and updated connector geometry. Meta, LinkedIn, YouTube and WhatsApp SVG icons use Font Awesome Free (CC BY 4.0, https://fontawesome.com/license/free); the Google product marks are locally drawn vector representations, not verified official assets. OneConnect uses the provided SVG.

### Wider diagram connections
Sections 02 and 03 now move surrounding cards outward by 85 design pixels per side on desktop (45 on compact desktop). SVG connections follow actual card edges. Mobile retains the previous compact arrangement; on narrower desktop screens the scene may scale slightly to fit. Both hero variants receive identical changes.

## Section 02 spacing update
Both designs: increased padding and row/column spacing for source and channel cards, and spaced the Sophia briefing below the channels. SVG connections still follow actual card edges. Section 03 and both heroes unchanged.

## Community Intelligence update
Restored four scroll stages from the supplied HTML, light neutral palette, shared navigation and stage controls. Informational popups remain disabled. Short screens and reduced motion use manual stage controls.

## Design 1 — Intelligence workflow hero
Google Ads, Meta Ads, GA4 and community/search signals feed OneTrac; Sophia AI is the intelligence layer, with briefing, marketing insights and lead opportunities. CRM, Content Hub, mail and alerts are action workflows. Four scroll stages: Connect, Understand, Discover, Act. Mobile/short screens and reduced motion use selectable stages. The diagram illustrates product capabilities; no live data processing. Design 2 and all ten shared sections are unchanged.

## Sophia portrait update
Both website designs embed the supplied 800 × 800 JPEG directly as the shared Sophia image asset. The same image is used by the hero, main portrait and all briefing/insight avatars. Layout, styles and JavaScript behavior are unchanged.

## Section 11 — light theme
Both designs retain their original hero and other sections. The final demo section uses the shared light-gray background, white cards and form, purple logo, light globe and pedestal, and existing animation. The form remains a frontend preview.

## Final CTA — localized dark animation panel
Both designs restore the dark globe, pedestal, orbit and particle styling within a rounded navy animation panel. The heading, section background, demo form and footer retain their existing styling.


## Notifications & Alerts — Signal Center
Both designs replace Section 05 with a continuous sample activity workflow: connected sources, OneTrac signal routing, notifications and alerts. No sticky scrolling or popups. Pause/replay controls, offscreen suspension and reduced-motion support. Sample events are illustrative, not real integrations. Other sections unchanged.

### Brand icon refinement
Replaced placeholder characters and simplified social marks in Community Intelligence, OneContent Hub and Platform Integrations. SVG vector outlines extracted from the installed Simple Icons and Font Awesome 5 Brands collections (https://simpleicons.org/ and https://fontawesome.com/). Brand colors applied locally; Google G uses a four-color vector; Bing legacy mark and existing Google product-specific icons are unchanged. No runtime icon CDN or font files required. All platform trademarks belong to their respective owners.

## Section progress strips
Removed the visible bottom progress strips in both designs with a scoped CSS override. Existing animation hooks, stage controls and the right-side journey rail are retained.

## Sophia portrait update
Replaced the shared Sophia asset with the supplied original 1024 × 1041 PNG. All seven instances per design (including Community Intelligence’s dynamically assigned image) use the new asset. No website CSS, markup or behavior changed. Selector screenshots refreshed.
