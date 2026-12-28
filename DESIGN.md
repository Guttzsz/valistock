---
name: ValiStock
description: Controle de validade e perdas para pequenos mercados. Menos perdas. Mais lucro.
colors:
  lona: "#115c2d"
  lona-deep: "#0b3f1f"
  verde-marca: "#15803d"
  chao-de-feira: "#eef0ea"
  papel: "#ffffff"
  tinta: "#17231b"
  tinta-secundaria: "#4c5a50"
  borda: "#dfe3d8"
  plaquinha: "#fde68a"
  plaquinha-borda: "#eec54a"
  plaquinha-tinta: "#2c2004"
  caixote-normal: "#16a34a"
  caixote-atencao: "#eab308"
  caixote-urgente: "#f97316"
  caixote-hoje: "#dc2626"
  caixote-vencido: "#6b0f24"
  caixote-estoque: "#4f46e5"
typography:
  display:
    fontFamily: "Barlow Condensed, Figtree, Segoe UI, sans-serif"
    fontSize: "2.85rem"
    fontWeight: 800
    lineHeight: 1
    letterSpacing: "0em"
  kpi:
    fontFamily: "Barlow Condensed, Figtree, Segoe UI, sans-serif"
    fontSize: "clamp(1.75rem, 21cqi, 2.9rem)"
    fontWeight: 800
    lineHeight: 1
    fontFeature: "tnum"
  title:
    fontFamily: "Barlow Condensed, Figtree, Segoe UI, sans-serif"
    fontSize: "1.4rem"
    fontWeight: 700
    lineHeight: 1.1
  body:
    fontFamily: "Figtree, Segoe UI, -apple-system, Roboto, Arial, sans-serif"
    fontSize: "15px"
    fontWeight: 400
    lineHeight: 1.5
  label:
    fontFamily: "Figtree, Segoe UI, sans-serif"
    fontSize: "0.72rem"
    fontWeight: 700
    letterSpacing: "0.05em"
rounded:
  sm: "9px"
  md: "12px"
  lg: "14px"
  overlay: "18px"
  pill: "999px"
spacing:
  container: "1200px"
  gutter-mobile: "0.85rem"
  gutter: "1.25rem"
  card: "1.35rem"
components:
  button-primary:
    backgroundColor: "{colors.verde-marca}"
    textColor: "{colors.papel}"
    rounded: "{rounded.md}"
    padding: "0.56rem 1.05rem"
  button-plaquinha:
    backgroundColor: "{colors.plaquinha}"
    textColor: "{colors.plaquinha-tinta}"
    rounded: "{rounded.md}"
    padding: "15px 26px"
  topbar:
    backgroundColor: "{colors.lona}"
    textColor: "{colors.papel}"
    height: "62px"
  card:
    backgroundColor: "{colors.papel}"
    rounded: "{rounded.lg}"
    padding: "{spacing.card}"
  kpi-plaquinha:
    backgroundColor: "{colors.plaquinha}"
    textColor: "{colors.plaquinha-tinta}"
    rounded: "{rounded.lg}"
  badge-vence-hoje:
    backgroundColor: "{colors.caixote-hoje}"
    textColor: "{colors.papel}"
    rounded: "{rounded.pill}"
---

# Design System: ValiStock

## Overview

**Creative North Star: "A barraca na hora da xepa"**

ValiStock is a feira stall at closing time, when whatever must sell today is the loudest thing on the stand. A green awning (lona) sits over every screen, and its scalloped valance hangs below the top bar. Each batch sits in a plastic crate whose colour says how urgent it is. The number the owner acts on, money at risk, is a yellow cardboard price plaque with a punched hole. The world contributes type, palette, density and that one signature move. Navigation, tables, forms and modals stay standard Bootstrap controls, because the people who use it are working.

It rejects the white-card, left-sidebar SaaS dashboard with a single blue accent, along with gradient blobs, glass, and coloured glows.

**Key Characteristics:**
- Awning-green shell derived from the user's accent colour, with a scalloped valance under it.
- One fixed status ladder: normal, atenção, urgente, vence hoje, vencido. It always runs in that order and uses the same crate colours.
- Condensed numerals (Barlow Condensed) for page titles, KPIs and prices. Figtree for everything people read or operate.
- Flat, bordered surfaces. Shadows only on things that float.

## Colors

The ground is a market-pavement neutral with a faint green tint. Over it sit the awning green and five crate colours that each carry a meaning.

### Primary
- **Lona** (#115c2d): the top bar, the auth band, active filter pills and success toasts. In the app it is computed as `color-mix(accent 66%, #08150d)`, so it follows the user's chosen accent.
- **Verde-marca** (#15803d): the default accent. Used for primary buttons, links (via its darker mix) and focus rings.

### Secondary
- **Plaquinha** (#fde68a, edge #eec54a, ink #2c2004): the cardboard price plaque. It marks money at risk, and it is the primary action whenever the action sits on the lona.

### Status (caixotes)
- **Caixote normal** (#16a34a), **atenção** (#eab308), **urgente** (#f97316), **vence hoje** (#dc2626), **vencido** (#6b0f24), **estoque baixo** (#4f46e5).

### Neutral
- **Chão de feira** (#eef0ea): the page ground. **Papel** (#ffffff): cards. **Tinta** (#17231b) and **tinta secundária** (#4c5a50): text. **Borda** (#dfe3d8): every surface edge.

### Named Rules
**The Act-Today Rule.** Solid #dc2626 belongs only to "vence hoje": the badge, the nav alert count and the danger toast. Losses and expired items use wine (#8f1530 for text, #6b0f24 for fills), never this red.

**The One Ladder Rule.** Statuses appear in a single order with fixed colours wherever they show up: badges, the dashboard legend and the landing crates.

## Typography

**Display font:** Barlow Condensed (700/800), self-hosted. It plays the hand-painted price-sign voice.
**Body font:** Figtree (variable, 300–900), self-hosted. It is the workhorse for UI, body text and data.

### Hierarchy
- **Display** (800, 2.85rem desktop / 2.15rem phone, lh 1): page titles and the auth wordmark.
- **KPI** (800, container-scaled 1.75–2.9rem, tabular): dashboard numbers and plaque values.
- **Title** (700, 1.4rem, lh 1.1): card titles, modal titles, empty-state titles.
- **Body** (400–700, 15px, lh 1.5): everything people read, including tables at 0.88rem with tabular numerals.
- **Label** (700, 0.72rem, uppercase, 0.05em tracking): KPI labels and table headers.

## Layout

The container is 1200px wide, padded 1.25rem (2.4rem/1.75rem from 992px, 0.85rem under 420px). KPIs sit in an auto-fit grid with a 172px minimum, which gives six across on desktop and two on a phone. From 992px the dashboard places urgent items and alerts in two columns (1.45fr / 1fr). Below 992px a fixed bottom nav replaces the desktop links. The landing uses 104px section rhythm (68px on mobile).

## Elevation & Depth

Surfaces are flat and use one 1px border. Shadows are reserved for floating layers:
- `0 14px 34px rgba(16,28,20,.16), 0 3px 8px rgba(16,28,20,.08)`: modals, dropdowns, toasts, the auth card.
- `0 10px 22px rgba(10,30,16,.24), 0 2px 6px rgba(10,30,16,.14)`: the scan FAB.

**The One Edge Rule.** A surface declares either a border or a shadow, never both.

## Shapes

Cards and KPIs use 14px corners, inputs 9px, buttons 10–12px, overlays 18px. Pills are for badges, nav links and filters. A plaque has one tighter corner (4–5px) and a punched hole. Crates on the landing carry a pill-shaped handle cut-out. The valance is a row of semicircles, built as a radial gradient in the shell colour.

## Components

- **Top bar (lona):** solid shell colour with white text and a scalloped valance hanging below. The active link is a white pill with green text.
- **Buttons:** primary is solid accent with white text and a darker mix on hover. Secondary is a white outline. On green grounds, the plaque yellow becomes the primary button. Loading uses a spinner in place of the label.
- **Badges:** a tinted pill with a small square in the crate colour. "Vence hoje" is solid red and "vencido" is solid wine.
- **KPI plaque:** the money-at-risk KPI is a yellow plaque with a punched hole. The other KPIs are white bordered tiles.
- **Inputs:** 9px corners, a stronger border on hover, and an accent border plus a 3px tinted ring on focus.
- **Lists inside cards:** they flatten into ruled rows, so a card never sits inside a card.
- **Status ladder:** a five-segment legend in crate colours, in ladder order.

## Do's and Don'ts

### Do:
- **Do** derive every brand tone from `--vs-accent-hue`, so all 8 accent choices and the day/night themes keep working.
- **Do** use Barlow Condensed for numbers people act on, and Figtree for labels, buttons and data.
- **Do** keep status colours in ladder order with the exact crate values above.

### Don't:
- **Don't** use #dc2626 for anything except "vence hoje".
- **Don't** put a border and a soft shadow on the same surface, or add coloured glows.
- **Don't** add eyebrow labels above headings, side stripes on rounded boxes, or gradient text.
