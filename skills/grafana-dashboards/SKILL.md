---
name: grafana-dashboards
description: Rules and traps for Grafana dashboard JSON (v2 schema, Infinity, Prometheus, TableNG tables). Use when creating, editing or debugging Grafana dashboards.
---

# Grafana dashboards

## Approach
- Read Grafana source at the deployed version's tag (`raw.githubusercontent.com/grafana/grafana/v<ver>/…`), not `main`: behaviour changes between minors.
- Without Grafana access, ask the user for a screenshot or to run queries; don't guess rendering.
- Edit JSON with a parser, not by hand; first check that re-serialising reproduces the file byte for byte, then validate after.
- Provisioned dashboards may be read-only: UI edits are then lost, change the file.

## Infinity (JSONata, `parser: backend`)
- Wrap `root_selector` as `([...])`; use `$map`, not `arr.{k: $}`.
- Variable query spec needs `"queryType": "infinity"` and `"refId": "variable"` beside `infinityQuery`; without them the variable is empty and every panel filtered by it shows no data.
- Frames are named by refId.
- Test offline: small Go program using `github.com/grafana/infinity-libs/lib/go/jsonframer` (`FramerTypeJsonata`) against a saved copy of the source JSON, with `${var:json}` substituted.

## Tables (TableNG)
- `joinByField` labels fields with the frame name, so Infinity columns become `X A`. Add `renameByRegex` `^(.+) A$` → `$1` right after the join.
- `organize` and overrides match display names.
- Fields used by data links (`${__data.fields.x}`): hide with override `custom.hideFrom: {viz: true}`; `excludeByName` empties the link.
- Sub-tables (`groupToNestedTable`): override matcher needs `"scope": "nested"`; defaults apply without it.
- Pill cell: splits on commas, one colour and text per pill (colour via regex value mappings), `custom.wrapText` to wrap.
- Styled or nested chips: markdown cell with inline-styled `<span>` built in the query (sanitiser keeps display, border, border-radius, padding, margin-left, background-color, color). Markdown has no row-height measurer: one chip per row.
- Widths: equal split unless `custom.width`; content-fit widths need the `table.refresh` feature flag.

## Prometheus / stat
- Label-less results (`count(...)`) are named after the expression: set `legendFormat`.
- Stat `textMode: value`: hover tooltip is the series display name.
