# OneTrac — Two hero designs

- `index.html`: design review and selection page.
- `design1.html`: latest V3 Light Workflow Hero, unchanged from the supplied latest version.
- `design2.html`: original V3 3D Orbit Hero, unchanged from the user's `OneTrac-Premium-Enterprise-V3-Refined-Colors(3).html`.
- `assets/`: selector preview images and favicon.
- `vercel.json`: clean URLs on Vercel.

## Local preview
Extract the ZIP. Open `index.html` in a browser, or run `python -m http.server 8000` in this folder and open `http://localhost:8000/`.

## Vercel
Push the extracted folder contents to a repository and import it into Vercel as an Other/static project. No build command or dependencies are needed. Serve the project root. Routes: `/`, `/design1`, `/design2`. HTML links are also retained for local preview; Vercel clean URLs redirect them to extensionless paths.

## Scope
Both original HTML documents are byte-for-byte preserved. The ten non-hero sections, global navigation and footer markup match. The workflow version has its own hero CSS and animation logic, including the hero-to-section-2 handoff. No live backend has been added; the original demo form remains a frontend preview.
