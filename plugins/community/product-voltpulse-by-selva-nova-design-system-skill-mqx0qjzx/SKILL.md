---
name: product
description: Apply the Product design system (VoltPulse by Selva Nova) — a light product-UI palette with one blue action accent and a Sky live-data accent, Inter type with tabular-mono data, hairline borders, and depth from layered shadow. Use when building HTML artifacts, app screens, dashboards, or marketing for VoltPulse / shared-property EV-charging energy intelligence, or whenever the active brand is "Product" / user:product.
user-invocable: true
---

# Product (VoltPulse by Selva Nova) — design system skill

## What is inside

A complete, reusable design-system package: canonical `DESIGN.md`, machine-readable `brand.json`, a reusable `colors_and_type.css` token foundation, focused `preview/*` cards, a runnable applied UI kit in `ui_kits/app/`, real preserved icons in `assets/icons/`, and a derived token engine under `system/`.

## Source context

Measured from the VoltPulse product code at `/Users/jreco/projects/voltpulse` (app theme tokens in `src/app/globals.css`; brand and design docs in `docs/`). The registered light palette mirrors the product's light app theme; the dark cinematic marketing theme contributes the Sky `accent-secondary`. Provenance and evidence snapshots live under `context/`.

## When to use this skill

- Building any artifact for **VoltPulse / Selva Nova** or shared-property EV-charging / energy-intelligence products.
- Any project whose active design system is **Product** (`user:product`).
- When you need a clean light product UI with disciplined color, tabular data, and "AI-powered not AI-generated" craft.

## How to use

1. Read `DESIGN.md` (principles, color, type, voice, imagery, layout, components, context, motion, anti-patterns).
2. Link or paste `colors_and_type.css` first; reference its custom properties — do not invent tokens outside the palette.
3. Match component shapes from `preview/components-buttons.html` and `ui_kits/app/` (load `ui_kits/app/index.html` to see them composed).
4. Use `assets/icons/` for real iconography; consult `README.md` for the package map and Preview Manifest; check `system/` and `source_examples/` for derived tokens and original product source.

## Design system highlights

- **One accent.** Blue `#1677ff` for actions/links/focus; **Sky `#38bdf8`** reserved for live data and the pulse motif; status red at the minimum.
- **Surfaces.** White canvas, `#f7f8fa` cards, `#d9dee7` hairline borders; **depth from layered shadow, not glow**.
- **Type.** Inter display/body (Geist optional upgrade), sentence case, tight tracking on large headlines; **all data is monospace + tabular-nums**.
- **Layout.** 8px baseline grid, 8px radius (12–18px large panels), 32px controls, asymmetric anchored composition.
- **Voice.** *El aliado cercano experto* — clear, warm, reassuring, expert, human. Explains, never boasts.
- **Proof over promise.** Show real product and real data; avoid blobs, glow, gradient washes, and abstract "AI" art.

## Provenance

Formalized by Open Design from candidate e08750b6-c16f-4a0e-b0e2-3a4694750af3.
