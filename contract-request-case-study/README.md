# CLM Enterprise — Contract Request Case Study

A UX case study walking through the Contract Request → Contract flow in the
CLM Enterprise ("Conga / CLM Enterprise") prototype project: the problem,
the identified flow and stakeholders, product benefits, who it's for, key
design decisions, the three-part solution (request-and-conversion flow,
permission setup / request routing, field mapping), success metrics, and
outcome.

Live, interactive case study: https://claude.ai/artifact/VvyM2PBJdRvoatij2k2wfL

## Structure

- `Main.dc.html` — the case study's content, as a Claude Artifact "Design"
  type board (`x-dc` custom-element markup, rendered by that artifact
  type's own runtime — `./support.js` is not included here, so opening this
  file directly in a browser or on GitHub Pages will not render it; use the
  live link above to view it as intended, or read the HTML as source/content).
- `canvas.json` — the Design-canvas index for this board (size, title, launch
  view).

This case study links out to three live prototypes also in this account's
GitHub, under `soumyaharichandan/prototypes-`:

- `clm-enterprise-supplier-prototype` — request-and-conversion flow (the combined Contract & Supplier request flow prototype)
- `clm-enterprise-request-routing` — permission setup / request routing
- `clm-enterprise-contract-request-mapping` — field mapping

## Updating

This is a snapshot pulled from the live artifact above. To refresh it,
re-export `Main.dc.html` and `canvas.json` from that artifact and replace
the files in this folder.
