# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users
- **Primary:** owners and staff of small food retailers in Brazil (mercadinhos, hortifrutis, padarias, quitandas). Staff register products and batches (lotes) with expiry dates, often on a phone in the stockroom or at the shelf; owners check the dashboard, losses and reports, often on a desktop or phone between other tasks.
- **Secondary (confirmed):** portfolio viewers — tech recruiters/devs judging product and interface craft, and prospective customers judging clarity and trust. The redesign must work for both.

## Product Purpose
ValiStock tracks expiry dates and losses so a shop sells or acts on products before they expire. Staff register products and batches; the system follows expiries automatically, raises alerts before a product becomes a loss, and reports money at risk, losses of the month and potential savings. Slogan: "Menos perdas. Mais lucro." Success: fewer expired products thrown away and visible savings.

## Positioning
Expiry-first stock control for small food shops: the unit of attention is the batch and its date, not the SKU count. Money at risk and potential savings are computed from real batches and costs.

## Operating Context
- Multi-tenant SaaS in production: static frontend (Vercel, custom domain valistock.com.br), FastAPI backend (Render), Postgres (Supabase).
- Installable PWA (mobile bottom nav, FAB for barcode scanning via camera) plus an Electron desktop shell that loads the site.
- Screens: landing (/), login, register, password recovery, onboarding, dashboard, produtos, validades, alertas, perdas, relatórios (Chart.js), categorias, fornecedores, localizações, usuários, histórico, planos (Stripe), configurações (theme, accent, notifications, MFA), financeiro (super admin), legal pages (termos, privacidade, cookies), instalar.

## Capabilities and Constraints
- Vanilla HTML/CSS/JS + Bootstrap 5.3 (CDN) + Chart.js; no build step. One shared stylesheet `frontend/static/css/style.css`; landing uses `frontend/landing.css`.
- JS renders markup with `vs-*` classes and Bootstrap classes/IDs; these hooks and all behavior must keep working unchanged.
- User-facing features that must survive: day / night / automatic theme, 8 selectable accent colors (azul, verde, roxo, laranja, vermelho, ciano, rosa, amarelo) persisted per user, status badges (normal, atenção, urgente, vence hoje, vencido, estoque baixo), cookie consent, PWA install sheet.
- Copy is Portuguese (pt-BR); much of the app copy is written without accents.

## Brand Commitments
- Name: ValiStock. Slogan: "Menos perdas. Mais lucro."
- Keep the green brand (default accent verde) and the existing logo mark (calendar/box with a check). Confirmed by the user for this redesign.

## Evidence on Hand
- Real product screenshot asset: `frontend/static/landing/scanner-produto.jpg`.
- Demo data comes from the backend seed (`backend/seed.py`). No customer testimonials, metrics, or press: do not invent any.

## Product Principles
- The date is the subject: urgency must read at a glance, before numbers.
- Money framing: losses and money at risk in R$, because that is what the owner acts on.
- Works one-handed on a phone in a stockroom as well as on a desktop.
- Redesigns change appearance only; every workflow and hook keeps working.
