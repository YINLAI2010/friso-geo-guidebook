# Friso Signature GEO Guidebook - Repository Rules

## Visual & Layout Standards
- **Typography:** Use `Outfit` (Google Fonts, weights 300-800) as the primary font family across all slides, headings, tables, and chart labels, with clean CJK fallbacks (`'PingFang HK', 'PingFang TC', 'PingFang SC', 'Noto Sans TC', 'Noto Sans SC', sans-serif`). Keep monospace fonts only for raw code/JSON-LD blocks and micro build tags.

## Delivery Workflow
- Before finishing any edit:
  1. Verify zero em dashes (`—`), zero overlapping text/axis labels, and standardized footers (`FRISO SIGNATURE | GEO SOLUTION (HK+CN)  |  BBDO` with `X / 41`).
  2. On every commit/push, update the Slide 1 bottom-right micro version tag (`build YYYY.MM.DD-HHmm`) to reflect the latest build so cache status is always visible.
  3. Stage, commit with a descriptive message, push to GitHub, and output the new commit hash.
