# Proposal & Presentation Standards (`AGENTS.md`)

This file is the single source of truth for building, reviewing, and updating HTML-based pitch decks and strategic proposals in `friso-geo-guidebook`.

## 1. Tone, Copy & Executive Storytelling
- **Client-Friendly Over Technical:** Design every slide from the client's perspective first. If a non-technical executive cannot grasp the main takeaway in 3 seconds, simplify the copy and replace jargon with plain business outcomes.
- **Plain English First:** Avoid deep technical jargon. Translate concepts into executive-friendly language focused on business impact, cost reduction, risk mitigation, and empirical data (e.g., use "Be the Answer AI Recommends", "Build Trust Across Top Sites", "Make Your Site Easy for AI to Read").
- **Zero Em Dashes:** Never use em dashes (U+2014 / em-dash) anywhere in HTML copy, comments, markdown, or commit messages. Use hyphens (`-`), colons (`:`), or commas instead.
- **Pluralized Case References:** Refer to past client work in general plural categories (e.g., *semi-public organizations, leading hospitality groups, and global beverage brands*) rather than naming confidential/sensitive clients unnecessarily.
- **Anonymize Niche Research Tools:** Keep third-party Chinese market research tool names (e.g., 5118, AIBase) anonymized behind neutral methodology labels in client-facing decks.
- **Data Integrity & Claims:** Match headlines strictly to audited numbers (e.g., never claim "leads Tier 1" if Signature is 0.0%). Separate real-world raw counts from black-box composite scores.

## 2. Visual, Layout & Hierarchy Standards
- **Visual-First by Default:** Maximize visual storytelling. Prefer diagrams, flowcharts, icons, side-by-side comparison cards, and visual mockups over bullet-heavy text slides whenever possible.
- **Color Palette & Typography:** Use `Outfit` typography with pure-white slide background (`#ffffff`), `#0f172a` (navy), `#dc2626` (crimson accent), `#059669` (emerald accent), and `#e2e8f0` (subtle borders). Match container background colors seamlessly when placing logos (e.g., `#000000` hub card for black-background logos).
- **Contrast, Visuals & Data Ordering:**
  - Pair light-mode data cards with dark-mode (`#0f172a`) visual proof/UI mockup cards (such as Ch 03 simulated `腾讯元宝` and `豆包` chat cards).
  - Convert crowded multi-column tables into 3-second scannable diagrams (e.g., *Blurred Bucket vs. Clear Lanes*, *Hub-and-Spoke Network Diagrams*, *3D spinning Apple iPhone UI vs. JSON-LD*).
  - Sort ranking/breakdown bars strictly in **descending numerical order** while preserving hero highlight borders; keep sequential numbering aligned across paired columns (`PILLAR 1-2-3`, `BAND 1-2-3`, `PRIORITY #1-3`).
  - **Equal-Height Paired Columns:** On 2-column split slides (e.g., chart + table) and multi-column card grids, use `align-items: stretch;` (or `items-stretch`) and `height: 100%; display: flex; flex-direction: column; justify-content: space-between;` on sibling containers (with `flex: 1 1 auto` on inner tables/lists) so left and right bottom edges always align cleanly.
- **Animation & Print Safety:** Scope entrance animations under `.slide.active`, use subtle hover lifts, and disable animations inside `@media print` (`animation: none !important; opacity: 1 !important; transform: none !important;`) so PDF exports render completely.
- **Favicons & Product Packshots:** Add crisp website favicons next to cited domains and official product packshots to illustrate portfolio crowding or comparisons.
- **Third-Party Image Optimization & Local Hosting:** Do NOT hotlink full-resolution external/third-party images directly in `index.html`. Always download, resize/compress to match actual display dimensions (e.g., max ~240px width for small packshots/thumbnails, background-removed PNG for logos), and store locally inside `assets/` (or `assets/favicons/`). Always reference relative paths with `onerror="this.style.display='none'"` fallback so slides load fast, work offline/in PDF exports, and never break if external URLs change.

## 3. Proposal Structure & Positioning Rules
- **Narrative Arc:** Why It Matters -> Methodology & TA Definition -> Market Benchmarks -> Root-Cause Diagnosis -> Content Demo (3-step flow: Message House -> Before/After Structure -> Real Editorial Slot) -> Prioritized Action Plan & Timeline -> Pre-Monitoring KPI Framework & Governance -> Differentiating Moats (Why Us).
- **Repo-Specific Chapter Rules (`friso-geo-guidebook`):**
  - **Ch 04 (Root-Cause Diagnosis):** Cover Legacy Line Dilution & Portfolio Positioning Gap, External AI Citation Sources (HK & CN), and Machine-Readability / Search-Intent Gaps (`7/20` tags, missing `llms.txt`, `IgG` vs. `乳铁蛋白` gap).
  - **Ch 06 (Recommendations & Governance):** Present **all HK recommendations first** (HK Checklist -> HK Partnerships), followed by **all CN recommendations** (CN Checklist/Governance -> CN Partnerships), then shared Data-First Approach and Rollout Timeline.
- **Commercial Hygiene:** Keep fee structures / agency pricing out of the main narrative deck; deliver them as a separate appendix or one-pager.
- **Dynamic References:** Never hardcode slide numbers when inserting or moving slides; always locate target `<section>` blocks by their headline/eyebrow text, then renumber all footers and update the navigation widget.

## 4. Workflow, Review & Engineering Habits
- **Git-First Automation:** Maintain all deck code in GitHub Pages (`index.html`). Make minimal, surgical edits that directly match the user's request without refactoring working sections.
- **Safe Remote Scripting (SSH):** When running multi-line Python scripts over SSH, use a heredoc (`ssh host 'python3 -' <<'EOF' ... EOF`) or PowerShell `@' ... '@ | ssh -o ConnectTimeout=5 -o BatchMode=yes host "python3 -"` instead of `python3 -c "..."` to avoid bash quoting hangs.
- **Build Tag Tracking:** Update the Slide 1 bottom-right build tag (`build YYYY.MM.DD-HHmm`) on every push.

## 5. Mandatory Pre-Push Verification Checklist
1. **HTML Balance Check:** Confirm matching `<div>` / `</div>` and `<section>` / `</section>` tag counts.
2. **Zero Em Dashes:** Scan modified files to confirm zero em-dash (`U+2014`) characters exist.
3. **Image & Asset Check:** Confirm zero full-resolution external third-party product/logo hotlinks remain in `index.html`; verify new assets are compressed and committed inside `assets/`.
4. **Pagination & Navigation:** Confirm sequential, unique `data-slide="1..N"` attributes, sequential slide footers (`N / total`), and bottom-right navigation total all match the actual `<section>` count.
5. **Cross-Reference & Proofread:** Verify Table of Contents (Slide 2), chapter eyebrow labels, and cross-slide references remain accurate after any slide reordering, and check for duplicate words/typos.
6. **Auth Gate Handler Check:** If `#auth-gate` exists in `index.html`, verify both `AUTH_HASH` and `function verifyAuthGate` are present in `<script>`.
7. **Clean Commit & Push:** Stage only relevant files (`index.html`, `assets/`, `AGENTS.md`), commit with a descriptive message, push to `main`, and report the new commit hash.

## Default Presentation & Layout Standards (All Future HTML Decks)

- **Pinned Header & Footer (3-Row Flex Layout):**
  - Every content slide (excluding Cover, section dividers, and Thank You) uses `display: flex; flex-direction: column; justify-content: space-between;`.
  - `.slide-header` (eyebrow + headline + optional subhead/controls) and `.slide-footer` (`flex: 0 0 auto;`) are pinned to the top and bottom with consistent alignment.
  - Never wrap `.slide-header` and main content inside a single `margin: auto` container (which causes headers to float down on sparse slides); always keep `<div class="slide-header">`, `<div class="slide-body">`, and `<div class="slide-footer">` as direct siblings.
- **Centered Body (~70% Viewport Proportion):**
  - `.slide-body` (`flex: 1 1 auto; display: flex; flex-direction: column; justify-content: center; align-items: center;`) keeps all main content vertically and horizontally centered in the open canvas between header and footer.
  - Target main content width/height footprint at roughly **70% of the viewport** so slides maintain generous breathing room and executive scannability.
- **Default Minimalist Animations (Print-Safe):**
  - Every slide includes subtle staggered entrance animations on `.slide-body` children (`opacity: 0 -> 1`, `translateY(14px) -> 0`, `0.45s cubic-bezier(0.22, 1, 0.36, 1)`, `60ms-90ms` stagger capped under `0.6s`).
  - Progress bars animate `width: 0% -> target%`; cards get subtle hover lift (`translateY(-2px)`).
  - Include `backface-visibility: hidden; -webkit-backface-visibility: hidden;` for macOS Safari stability.
  - Mandatory `@media print` override: force `animation: none !important; transition: none !important; opacity: 1 !important; transform: none !important;` so static PDF exports capture final states cleanly.
- **macOS & 4K Display Support:**
  - Prevent macOS trackpad bounce (`overscroll-behavior: none;`), avoid `scroll-snap-type: y mandatory`, and throttle custom `wheel` listeners (~600-800ms lock, ignore `Math.abs(deltaY) < 30`).
  - Use `100dvh` with `100vh` fallback.
  - Include `@media screen` proportional scaling for **2K (`min-width: 2200px`)** and **4K (`min-width: 3000px`)** displays so content fills the 16:9 frame crisply without affecting standard laptops or `@media print`.
- **Default Client-Side Password Gate:**
  - Protect confidential proposals with a minimalist full-screen `#auth-gate` overlay using SHA-256 hash verification via `crypto.subtle.digest` (never store plaintext password in JS).
  - Default password: **`bbdo2027`** (unless specified otherwise per client).
  - Store unlock state in `sessionStorage` and hide `#auth-gate` under `@media print` (`display: none !important;`).
  - Ensure the JS handler (`function verifyAuthGate` and `AUTH_HASH`) is injected alongside the `#auth-gate` HTML; when automating insertion, guard on `function verifyAuthGate` (not bare `verifyAuthGate`, which already matches `onsubmit="return verifyAuthGate(event);"`).
- **Inline Keyword Bubbles (`.kw-bubble`):**
  - **English AI Engine Equivalents & Product Pairs:** Always include both Chinese and English names for AI platforms (e.g., `Google AI`, `Doubao`, `Qwen`, `Yuanbao`, `Ernie`, `Quark` alongside their Chinese names), as well as core HK-CN product naming pairs (`FRISO SIGNATURE™`, `Friso Signature`, `美素佳儿签名版`, `美素佳兒簽名版`) and key brand/intent chips inside table `CORE INTENT / SAMPLE PROMPTS` columns (e.g., `Wyeth`, `ILLUMA`, `Mead Johnson`, `Friso Gold`, `Friso Prestige`, `IgG`, `HMO`, `Watsons`, `Mannings`, `HKTVmall`).
  - **Punctuation Spacing:** Avoid awkward gaps before commas or periods immediately following a `.kw-bubble` pill.
