# Friso Signature GEO Guidebook - Repository Rules

## Visual & Layout Standards
- **Typography:** Use `Outfit` (Google Fonts, weights 300-800) as the primary font family across all slides, headings, tables, and chart labels, with clean CJK fallbacks (`'PingFang HK', 'PingFang TC', 'PingFang SC', 'Noto Sans TC', 'Noto Sans SC', sans-serif`). Keep monospace fonts only for raw code/JSON-LD blocks and micro build tags.

## Delivery Workflow
- Before finishing any edit:
  1. Verify zero em dashes (`—`), zero overlapping text/axis labels, and standardized footers (`FRISO SIGNATURE | GEO SOLUTION (HK+CN)  |  BBDO` with `X / 41`).
  2. On every commit/push, update the Slide 1 bottom-right micro version tag (`build YYYY.MM.DD-HHmm`) to reflect the latest build so cache status is always visible.
  3. Stage, commit with a descriptive message, push to GitHub, and output the new commit hash.

## Pre-Push HTML & Layout Guardrail (Mandatory)

Before running `git commit` or `git push` on any `.html` file (especially `index.html`):

1. **Balanced Tags Check:** Verify every opening `<div>` and `<section>` has a matching closing `</div>` / `</section>`. No slide container may swallow the following slide.
2. **Sibling Slide Isolation:** Confirm each slide's footer (`N / 41`) remains strictly inside its own container, and consecutive slides never bleed together on screen.
3. **Automated Count Verification:** Run:
   - `grep -o "<div" index.html | wc -l` vs. `grep -o "</div>" index.html | wc -l`
   - `grep -o "<section" index.html | wc -l` vs. `grep -o "</section>" index.html | wc -l`
   Halt the push immediately if any count mismatches.
