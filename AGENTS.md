# Agent Guidelines (`friso-geo-guidebook`)

## 1. Tone, Copy & Language Rules
- **Zero Em Dashes:** Never use em dashes (`&#8212;` / em-dash) anywhere in HTML copy, comments, or commit messages. Use hyphens (`-`), colons (`:`), or commas instead.
- **Plain, Executive-Friendly English:** Avoid unnecessary technical jargon where plain language works better (e.g., use "Be the Answer AI Recommends" instead of "Share of Model & Attribution"; "Build Trust Across Top Sites" instead of "Cross-Source Consensus"; "Make Your Site Easy for AI to Read" instead of "Retrieval-Optimization").
- **Enterprise Proof Framing:** Always pluralize client/industry examples (e.g., "semi-public organizations, leading hospitality groups, and global beverage brands") so case counts never sound limited.
- **Tool Anonymization:** Keep third-party Chinese market research tool names anonymized behind neutral methodology labels in client-facing slides.

## 2. Visual, Layout & Hierarchy Standards
- **Brand Palette:** Pure-white slide background (`#ffffff`), `Outfit` typography, dark navy (`#0f172a`) headers/cards, crimson red (`#dc2626`) hero accents, emerald (`#059669`) technical/readiness accents, soft slate borders (`#e2e8f0`).
- **Contrast & Layering:** Pair light-mode data cards with dark-mode (`#0f172a`) visual proof/UI mockup cards (such as the Ch 03 simulated `腾讯元宝` and `豆包` chat snapshots) for clear visual separation.
- **Data Visualizations & Mockups:**
  - Use realistic, interactive HTML/CSS/JS visual metaphors rather than plain text walls (e.g., the Ch 01 3D spinning Apple iPhone UI vs. structured JSON-LD store schema with `Overview / Human Path / AI Bot Path` toggles).
  - Sort ranking/breakdown bars strictly in **descending numerical order** while preserving hero highlight borders (e.g., `Friso Signature 12.6%` above `Friso Mum 6.7%`).
  - Keep sequential numbering aligned across paired columns (`PILLAR 1-2-3` matching `BAND 1-2-3` and `PRIORITY #1-3`).
- **Animation & Print Safety:** Scope entrance animations under `.slide.active`, use subtle hover lifts, and disable animations inside `@media print` (`animation: none !important; opacity: 1 !important; transform: none !important;`) so PDF exports render completely.
- **Third-Party Image Optimization & Local Hosting:** Do NOT hotlink full-resolution external/third-party images directly in `index.html`. Always download, resize/compress to match actual display dimensions (e.g., max ~240px width for small packshots/thumbnails, WebP or compressed PNG), and store them locally inside `assets/`. Reference relative paths (`assets/<name>.png`) with `onerror="this.style.display='none'"` fallback so slides load fast, work offline/in PDF exports, and never break if external URLs change.

## 3. Deck Structure Rules
- **Ch 01 (Why GEO Matters):** Progress from blue links to AI answers -> Human vs. AI Bot retrieval (3D iPhone vs. JSON-LD) -> 3 Dimensions of GEO Success (plain English + mini visual proof panels) -> Brand narrative control risk.
- **Ch 03 (CN Audit):** Pair CN legacy-line dilution data with dark-mode simulated `腾讯元宝` / `豆包` chat UI mockups.
- **Ch 04 (Root-Cause Diagnosis):** Cover all 3 root causes cleanly: Legacy Line Dilution & Portfolio Positioning Gap (why AI groups all lines together), External AI Citation Sources (HK & CN), and Machine-Readability / Search-Intent Gaps (`7/20` tags, missing `llms.txt`, `IgG` vs. `乳铁蛋白` gap).
- **Ch 06 (Recommendations & Governance):** Always present **all HK recommendations first** (HK Checklist -> HK Partnerships), followed by **all CN recommendations** (CN Checklist/Governance -> CN Partnerships), then shared Data-First Approach and Rollout Timeline.

## 4. Mandatory Pre-Push Checklist
1. Run HTML `<div>` and `<section>` open/close tag balance check across `index.html`.
2. Verify zero em dashes (`&#8212;` / em-dash) exist in modified files.
3. Confirm all slide footers (`N / total`) and the bottom-right navigation widget reflect the exact current slide count.
4. Visually confirm zero text clipping, overflow, or misaligned grid heights on modified slides.
5. Update the Slide 1 bottom-right build tag (`build YYYY.MM.DD-HHmm`).
6. Stage, commit with a clear descriptive message, push to GitHub, and return the new commit hash.
7. Confirm no newly added external third-party product/content images are hotlinked at full resolution; verify they are resized and bundled inside `assets/`.
