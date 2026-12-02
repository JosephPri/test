# Combined Martini + Scrollytelling template

Yes, the two styles can share a Quarto website. Martini describes a narrative structure (guided explanation followed by reader exploration), while Closeread supplies scroll-driven presentation. They do not require separate websites.

This starter uses the Martini template’s docked sidebar, Cosmo theme, and shared website configuration, with the original Martini chart layout for Finding 1 and a page-level `closeread-html` format for Finding 2. Keeping the scroll page separate gives its sticky chart room and avoids competing controls. Only the scroll page loads Closeread. Both pages load Vega Embed through OJS; no duplicate global CDN scripts are needed.

## Preview and render

From this folder:

```sh
quarto preview
quarto render
```

Quarto is required; the Closeread extension is already included under `_extensions/`. JavaScript and internet access are needed to load the OJS/Vega libraries. No Python notebook execution is required. Generated HTML goes to this folder's `docs/`. Preview through Quarto or HTTP rather than opening HTML directly with `file://`.

## Files to customize

- `_quarto.yml`: project title, shared navigation, output directory, explicit render list.
- `index.qmd`: hook, questions, audience, dataset metadata.
- `finding-01-martini.qmd`: guided explanation followed by interactive exploration.
- `finding-02-scrolly.qmd`: six scroll steps and the matching signal updates.
- `charts/`: replace the four original Vega-Lite JSON files with your exports.
- `limitations.qmd` and `reference.qmd`: methodological caveats and citations.
- `styles.scss`: shared visual styling.

## Original charts preserved

`charts/martini/` contains byte-for-byte copies of the Martini template’s `placeholder_chart.json` and `scatter_placeholder.json`. Finding 1 keeps their original appearance and tooltip interactions; no new selectors or filters are added.

`charts/scrollytelling/` contains byte-for-byte copies of the Scrollytelling template’s corresponding files. These already define `highlight` and `x_threshold`. Finding 2 uses both original charts and their original highlighting/zoom behavior. The separate folders prevent the identical filenames from colliding.

Maintain the pairings `[@cr-plot1]` → `#cr-plot1` → `#chart1` and `[@cr-plot2]` → `#cr-plot2` → `#chart2`. Signal names in the OJS updates must match the JSON. The bundled Closeread uses document-wide trigger indices: the bar chart uses steps 0–2 and the scatter chart uses steps 3–5. Reverse scrolling restores earlier signal values.

The sidebar is shared across all pages. Clicking Finding 2 opens its `closeread-html` page; other pages use ordinary HTML. Quarto’s responsive sidebar may collapse on smaller screens.

## GitHub Pages

Follow the supplied setup and publishing guide, with the output path adjusted relative to this project:

- Template copied to repository root: `output-dir: docs`.
- Template copied to `M4/`: `output-dir: ../docs`.
- Template retained at `Combined/dsci320_template3-combined/` under the repository root: `output-dir: ../../docs`.

The default remains local `docs/` to avoid overwriting another project's output. Change it deliberately before publishing. Run `quarto render`, then commit/push the source and generated root `docs/`; configure GitHub Pages to serve that directory as described in the guide. Render again after every source change before pushing. Nothing is published automatically by this starter.

These files are a starting point, not a substitute for the M4 rubric. All data and findings currently shown are illustrative examples.
