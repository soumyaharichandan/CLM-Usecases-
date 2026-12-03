# CLM Enterprise — Supplier Request Case Study

A UX case study walking through the Supplier Request → Supplier flow in the
CLM Enterprise ("Conga / CLM Enterprise") prototype project — a structural
sibling to the Contract Request case study, with the Supplier-domain
criteria, mapping and conversion flow in place of the Contract-domain one.

Live, interactive case study: https://claude.ai/artifact/VUMNQhJ5yA9Hsfo7Sn3ZJ1

## Structure

- `Main.dc.html` — the case study's content, as a Claude Artifact "Design"
  type board (`x-dc` custom-element markup, rendered by that artifact
  type's own runtime — `./support.js` is not included here, so opening this
  file directly in a browser or on GitHub Pages will not render it; use the
  live link above to view it as intended, or read the HTML as source/content).
- `canvas.json` — the Design-canvas index for this board (size, title, launch
  view).

This case study links out to the Supplier-domain field-mapping prototype,
also in this account's GitHub, under `soumyaharichandan/prototypes-`:
`clm-enterprise-supplier-request-mapping`.

## Updating

This is a snapshot pulled from the live artifact above. To refresh it,
re-export `Main.dc.html` and `canvas.json` from that artifact and replace
the files in this folder.
