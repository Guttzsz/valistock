---
version: 1
slug: "frontend-templates-dashboard-html"
primary_target: "frontend/templates/dashboard.html"
related_targets: ["frontend/index.html","frontend/static/css/style.css"]
---

# Surface brief: ValiStock app shell + landing (visual redesign)

- **Scope:** every authenticated screen (frontend/templates/*.html via frontend/static/css/style.css + nav.js markup), auth screens, and the landing (frontend/index.html + landing.css).
- **Mode:** Operate for the app; the landing is Persuade inside the same world.
- **Audience:** shop owners/staff (task) and portfolio viewers (recruiters + prospects).
- **Job:** see at a glance what expires and how much money is at risk, then act.
- **Constraints:** appearance only. Keep every id, class hook, Bootstrap behaviour, JS, copy, the green brand + logo mark, day/night/auto theme and the 8 accent colors.

## Direction contract

**THESIS:** ValiStock is the feira stall at xepa hour: the batch that must sell today is the loudest thing on the stand. Refuses the white-card-sidebar SaaS default.

**OWN-WORLD:** Deep awning green shell (accent-derived) with a scalloped awning valance under the top bar; warm-neutral market-pavement ground; status = plastic-crate colours on one fixed ladder (green, yellow, orange, red, wine); "vence hoje" red reserved for act-today only; numbers in Barlow Condensed like hand-painted price plaques, UI in Figtree; the "valor em risco" KPI is a yellow cardboard price plaque with a punched hole.

**STORY:** The owner opens the app, reads money at risk and today's batches first, follows "Ver todos" to Validades and acts (offer, register loss), using standard nav, tables, forms and modals.

**FIRST VIEWPORT:** Dashboard: green awning top bar with nav and avatar; condensed greeting; status ladder strip; six KPI plaques in one row (desktop) / 2-col (phone); urgent list with crate-colour markers and big condensed days-left; unread alerts beside it.

**FORM:** Grounded candidate 3 of 7 (Feira livre stall), assigned by the roll. seed:6cf3f61fa22960bf. Raises: metro (numerals as interface), orienteering (one reserved act-now colour), botanical (single fixed status ladder).

**FINISH:** "unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance"
