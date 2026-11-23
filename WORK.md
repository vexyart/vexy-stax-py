---
this_file: WORK.md
---

# Work log

## 2026-11-24 — fly-january 0.1.1

- `./build.sh docs` passed in strict mode with zero warnings and regenerated 16 HTML pages in `docs/`. The site uses unbranded chrome and keeps the light/dark switch.
- Static checks found no branded menus or labels in the chrome. The 48 Fly stylesheet and script references matched the installed assets, all 16 pages used the generic MaterialX favicon, and all 144 existing heading anchors survived.
- Ruff passed. Before and after migration, pytest reported 78 passed, 3 pygfx skips, 2 slow tests deselected and 2 Blender still-render failures. Blender aborted in both views on this host, which exposed no Metal device.
- The Playwright test module was excluded before collection because it starts a browser driver on import. Browser checks are reserved for the orchestrator.

## 2026-10-18: documentation plugins

- Use MaterialX search, inherited metadata and a topic index; keep ordered navigation in awesome-nav.
- The documentation wrapper installs the plugins required by this site.
- Strict documentation build and rendered output checks passed.
