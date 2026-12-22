# Research and partnership visualization standard

## 1. Map each source table to a figure
Maintain a machine-readable source table with metric, period (start/end and annual/interim), unit, original value, original document/page, calculation and restatement status. Reconcile against the filing; preserve negatives, zeros and missing values (missing is not zero). Choose the analytical question before choosing the chart.

| Source | Figure | Rule |
|---|---|---|
| Annual operating metrics | Bar chart | Compare periods per metric; facet revenue, cash flow, profit and margins by unit; use zero baselines and show losses below zero |
| Annual metrics | Combined trend figure | Align separate panels on a common time axis; merge compatible units only, never money and percentages on one axis |
| Product revenues and gross margins | Two-panel trend chart | Revenue and margin panels; consistent product colors, units and reporting-period labels |
| Partnership matrix and priority | Complementarity cross-map | Map each party's capabilities, joint opportunity, commercial path and qualitative priority |
| Sector work packages | Joint solution diagram | Customer at top; partners and delivery flow in center; procurement, revenues, pilot and acceptance below |

Annual and interim totals are not equivalent periods. Mark interim amounts separately with a dashed break, separate panel or explicit label; do not imply year-on-year growth between full-year and half-year amounts. Compare matching interim periods where available. Use disclosed gross-margin definitions, not a simple average of segment margins. Prefer absolute differences when a near-zero or negative denominator distorts growth rates.

## 2. Visual system
- White background; deep blue #173B87, bright blue #087EB8, pale blue #E7EEF9 / #E3F3FA, neutral #F1F3F5, text #16222D, rule #CDD4DB. Keep entity/product colors consistent across figures; use gray for comparison or background. No gradients, shadows, 3D bars or ornamental icons.
- Follow report typography: SimSun for Chinese, Times New Roman for Latin text and numerals. Disclose substitutes. Keep labels readable at inserted Word size (at least 9 pt recommended); concise legends, direct labels when helpful, adequate whitespace.
- Light gridlines, units, ticks and truthful baselines. Avoid misleading dual axes, truncated bar baselines and disproportionate areas. Use distinct markers/line styles for grayscale readability.
- Prefer a landscape 16:10 artboard (e.g., 4800×3000 px at 300 DPI), adapting to content. Number figure captions and include full clickable primary-source URLs in Word. Public samples must label illustrative data/proposals rather than claim to be filings.

## 3. Complementarity cross-map
Extract both parties' capability lists and individual opportunities. Classify complementary, compatible, procurement and longer-term paths. Map contributions, customer need, joint product and revenue ownership, then place in a quadrant or cross-map by qualitative priority. If numeric axes or area encoding are used, define scores and weights; without measurements use qualitative cells and avoid implying precision. Identify competition/channel conflict and distinguish suggestions from executed transactions.

## 4. Joint sector solution
Use one diagram per sector and a consistent reading order:
1. Customer: buyer roles, workload and procurement objective at top.
2. Partners: left and right columns for each party's independently deliverable capabilities and opportunities, consistent entity colors.
3. Joint delivery: authorized data, integrations and workflow in the center. Include only relevant interfaces (e.g., HPC/Slurm, containers/Kubernetes, model registry/gateway). Distinguish data, resources, controls and money; do not mix financial with technical arrows.
4. Commercial relationships: buyer → contract/pricing structure → each partner's revenue streams. Choose distribution, licensing, compute-hours, usage, project or operations fees as appropriate; never fabricate prices, fixed splits or signed deals.
5. Pilot/acceptance: scope, metrics, data permission and responsibility; do not invent target thresholds. Higher education: research jobs, teaching workspace, completion, provisioning, billing and access. Manufacturing: CAE simulation, human engineer review, cost and data authorization. Transportation: offline historical flow prediction, edge inference, P95 latency, offline operation; no safety-critical decision control. Energy: engineering computation, private knowledge provenance and audit, separation of production/management networks, external compute only for approved data.

## 5. Delivery and verification
Keep source data and reproducible plotting source (Python/Matplotlib or vector tooling). Export PNG and editable SVG/PDF when supported; use descriptive filenames, figure numbers and source index. Inspect both full-resolution output and inserted Word size for clipping, line crossings, arrows, legibility, values, units, periods, sources and responsibility boundaries. Preserve the existing Word fonts and spacing rules. Public publication requires separate authorization; default to anonymized illustrative examples.

## 6. Examples
[assets/examples](../../assets/examples/) contains English vector style examples with anonymous partners and synthetic numbers: bars, combined trend lines, product trends, complementarity map and four sector solutions. These illustrate method and do not represent actual financial data or executed deals.
