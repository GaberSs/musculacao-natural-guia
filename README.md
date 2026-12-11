# Musculação Natural (Guia) — Landing page

The live sales page for a natural-bodybuilding guide, hand-coded in vanilla HTML
and CSS — no framework, no build step. Content is in Portuguese (product aimed at
the Brazilian market).

**Live demo:** https://gaberss.github.io/musculacao-natural-guia/

## Highlights

- **Pure HTML + CSS**, no framework or dependencies beyond Google Fonts
  (Manrope / Inter).
- **Responsive** across phone, tablet and desktop (mobile-first, ~19 media
  queries).
- **Light/dark theme toggle** built from scratch with CSS custom properties.
- Sticky conversion bar, anchored navigation, long-form sectioned copy (modules,
  offer, FAQ) and a checkout call-to-action.

## Structure

Single self-contained file — `index.html` — with styles in a `<style>` block and
a small amount of vanilla JS for the theme toggle and sticky bar. The checkout
button points to an external payment provider (Kiwify).

> Note: this page carries live marketing/analytics tags and a working checkout
> link, since it's the real published page — not a stripped mockup.
