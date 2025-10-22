<!-- Copilot instructions for ABCO_Master_Training_Hub_Package -->
# Quick instructions for AI coding agents

These instructions are a compact, actionable guide to make useful edits in this repository quickly.

- Repo purpose: a self-contained static "Training Hub" website (single-page HTML UI + data JSON) that provides SOPs, training modules, quizzes and a 600+ parts catalog (catalog stored in `parts.json` / `catalog/parts.json` pattern).
- Primary artifact: `ABCO_Master_Training_Hub_v2.html` — the main SPA-like HTML file that renders the dashboard and the parts browser. Edits to UI, text, or behavior generally go here.
- Data source: `parts.json` (top-level) is the master parts catalog used by the site. The HTML expects either an embedded PARTS_DATA array or a fallback fetch at `catalog/parts.json`.

What to look for before editing
- To change UI copy, layout, or tabs edit `ABCO_Master_Training_Hub_v2.html` (styles, tabs, and most interactive logic live inline).
- To change catalog data: update `parts.json` (the canonical JSON) and, if used, regenerate any embedded `PARTS_DATA` in the HTML. Search for the string `PARTS_DATA` in `ABCO_Master_Training_Hub_v2.html` to find the embedded array placeholder.
- Image assets referenced in the JSON live under `catalog/assets` or `assets/` paths. Edits to images must preserve those relative paths or update both JSON and HTML references.

Build & run
- This is a static site. You can preview locally by opening `ABCO_Master_Training_Hub_v2.html` in a browser. If you need file:// limitations removed (CORS/fetch), run a local static server in the repo root. Example (PowerShell):

```powershell
# serve current folder on port 8000 (Python 3)
python -m http.server 8000
# then open http://localhost:8000/ABCO_Master_Training_Hub_v2.html
```

Project-specific conventions & patterns
- Single-file SPA: Most JS, CSS and content are in `ABCO_Master_Training_Hub_v2.html`. Small edits should prefer adding small vanilla JS functions rather than introducing frameworks.
- Embedded vs external catalog: The HTML attempts to use an embedded `PARTS_DATA` const for offline file:// usage, and falls back to fetching `catalog/parts.json`. When updating `parts.json`, prefer updating both the JSON file and the embedded PARTS_DATA to keep parity.
- Modal and search behavior: The HTML contains two distinct modal implementations and multiple `searchParts()` functions (older and newer). If you change search behavior, update all usages and the DOMContentLoaded wiring to avoid duplicate functions.
- Accessibility: Buttons and toggles use plain `onclick` handlers; keyboard handling is minimal. If adding features, keep handlers unobtrusive and add ARIA labels where possible.

Key files to reference (examples)
- `ABCO_Master_Training_Hub_v2.html` — main UI, CSS, JS, and embedded catalog logic. See the `Catalog / PARTS_DATA` and `loadCatalog()` / `renderParts()` implementations.
- `parts.json` — canonical parts catalog used by the site. Fields commonly used: `part_number`, `part_name`, `location`, `function`, `how_it_works`, `tools`, `removal_steps`, `troubleshooting`, `estimated_time`, `good_criteria`, `bad_criteria`, `upsell`, `safety_tip`, `efficiency_tip`, `real_image`, `diagram_image`, `good_example_image`, `bad_example_image`.
- Other HTML pages in repo (e.g., `SOP_Handbook_Master.html`, `Master_Dismantling_Process.html`) — linked resources the main page points to; keep URL paths stable when renaming.

Editing checklist for PRs (minimal)
1. Update `parts.json` when changing or adding part records. If you rely on the embedded catalog for offline use, update the HTML `PARTS_DATA` constant too.
2. Run a local static server and visually inspect the dashboard, parts browser, and at least one modal detail view for affected parts.
3. If you add new assets, include them under `catalog/assets` or `assets` and ensure paths in JSON reference them.
4. Keep changes minimal and self-contained in the HTML for UI tweaks. If adding more JS code, prefer a separate `.js` file and link it near the bottom of the HTML.

Examples the agent can use
- To render part details the site expects `part.part_number` and `part.part_name` — use these exact keys when adding items to `parts.json` to avoid empty titles.
- When adding category filtering, match category strings to text already present in `parts.json` (e.g., use words like "engine", "body", "electrical") since the current filter is a simple substring match.

Edge cases & gotchas
- Duplicate function names: There are two `searchParts()`/`showPartDetail()` implementations inside the HTML — be careful to edit or consolidate them consistently.
- Offline vs server fetch: If you open the HTML using file://, fetch calls may fail. Use the embedded PARTS_DATA or run a local static server for development.
- Image onerror fallbacks: Images often rely on `onerror` attributes to load a placeholder — don't remove them unless you update all image tags.

If you need more
- Tell me whether you want: 1) a small UI tweak inside `ABCO_Master_Training_Hub_v2.html`, 2) a data update to `parts.json`, or 3) to extract scripts/styles into separate files. I can prepare the PR with tests (visual + small automated checks) and a short README addition.

-- End of file
