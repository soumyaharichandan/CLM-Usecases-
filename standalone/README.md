# Standalone, dependency-free case studies

Plain HTML versions of both case studies, with no external runtime
dependency — open `contract-request-case-study.html` or
`supplier-request-case-study.html` directly in a browser (no server
needed) and click through the full flow offline.

- `contract-request-case-study.html`
- `supplier-request-case-study.html`
- `prototypes/` — the linked prototype builds each case study's
  "View prototype →" links point to, also fully self-contained:
  - `contract-supplier-end-to-end.html` — combined Contract & Supplier
    Requests end-to-end flow
  - `request-routing.html` — permission setup / request routing
  - `contract-request-mapping.html` — Contract field mapping
  - `supplier-request-mapping.html` — Supplier field mapping

Keep this folder structure intact when downloading — the case study
pages link to the prototypes using relative paths
(`./prototypes/...`).

## How these differ from the other folders here

`contract-request-case-study/` and `supplier-request-case-study/` hold
the original Claude Artifact "Design" board source (`Main.dc.html` +
`canvas.json`), which needs that artifact type's own runtime to render
and won't open standalone. This `standalone/` folder has the same
case study content with that runtime dependency stripped out and the
prototype links rewired to local files, so it opens anywhere.

## Updating

These are a snapshot. To refresh, re-export from the live artifacts
and re-run the conversion (strip the runtime script and `<x-dc>`/
`<helmet>` wrapper tags, then rewrite the prototype links to the
local `./prototypes/...` paths) rather than hand-editing these files.
