# Redline AI — design case study

Contract redlining against playbooks, inside X-Author.

Standalone bundle: open `index.html` in any browser. It works offline, with no
sign-in and nothing to install.

| File | What it is |
| --- | --- |
| `index.html` | The case study. Start here. |
| `authoring-prototype.html` | Rules and playbook authoring (Solutions Setup) |
| `review-prototype.html` | Running and reviewing a redline (X-Author) |
| `img/` | The 15 screenshots the case study uses |

## What works offline

Every prototype link in the case study opens the local file. The four
**Detail flow** buttons in *The flow* open their modals. All screenshots load.
Both prototypes run in full — Tailwind and the icon library are inlined rather
than loaded from a CDN, which is why `authoring-prototype.html` is about 1.2 MB.

Verified with all HTTP and HTTPS traffic blocked at the browser: zero network
requests attempted, no console errors, no broken images.

## One link still points at the web

The two "Wireframe boards" links go to the layout canvas on claude.ai. That is
a design canvas rather than a web page, so it cannot be bundled — it needs
internet and a sign-in. Everything else is local.

## Keep the folder together

`index.html` finds the prototypes and images by relative path. Moving it out of
this folder on its own will break those links.

## Serving it

No build step. With GitHub Pages enabled on this repository
(Settings → Pages → Deploy from a branch → `main` → `/` root), it is served at
`/redline-ai-case-study/`. A `.nojekyll` file at the repo root keeps Pages from
running the files through Jekyll.
