# LAB 69 — Test log / سجل الاختبار

**المطور مرتضى / Developer Mortada** · Developer: MURTAZA · 2026-12-30 22:00 Asia/Baghdad slot

## Method

20 real tester subagents in parallel, different angles, each scanning the
whole page: §1–2 calculations, §3–4 ORC/flash/HX, §5–6 GSHP/drift,
§7–8 scaling/economics, dashboard 14 KPIs, Sabouna AI, bilingual RTL/LTR,
phone viewport (headless Chromium 390×844), animation v2, strict CSV,
export/edge inputs, accessibility, performance, footer/contact/credit,
simplified-model labels, JS robustness (node --check + 603-case fuzz),
charts, README/docs consistency, warnings logic, design/identity.
Then fixes, then 5 re-check tester subagents (A–E), further fixes from
re-check findings, and coordinator final checks (node --check on the
extracted script = OK; DOM-stub harness executing the page script:
14 KPI cards rendered, defaults as below, synthetic CSV accepted
12 rows; hand recomputation of all defaults).

## Defaults verified (hand + executed code)

Reservoir 90.0 °C · heat-in-place (simplified) 190.18 PJ · recoverable
28.53 PJ · doublet 9.405 MWth · breakthrough (simplified) 25.1 yr ·
ORC net 593 kW · ORC η 8.05% · HX duty 5.756 MW · ε 0.656 ·
GSHP COP 4.62 · borehole (simplified) 313 m · drift (simplified,
+ = cooling) 3.50 K · LSI screen 1.03 · LCOE (simplified) 0.1213 $/kWh.
Also: pump 128.2 kW, Δp total 1.865 MPa, flash (simplified, after
default fix) 900 kW, LMTD 23.03 K, seasonal electricity 3,894 kWh,
NPV +$2,104,930, payback 7.94 yr, synthetic CSV 9,999→7,805 kWth,
trapezoidal 71,317.2 MWh_th.

## Bugs found by the 20 testers and fixed

- Canvas backing-store realloc every frame on odd widths (rounding) —
  fixed in hero/background/charts; height changes now resize too.
- Reduced-motion hero not redrawn on resize/language — fixed.
- Sabouna: English quick question bypassed local answer; CSV answer not
  live; no fetch timeout — fixed (20 s AbortController, live CSV values,
  re-analyse before answering).
- Validation gaps: negative fricF/dpRes/flashW/tariff/emisF/opex/
  elecPrice/ext/inj MWh/silica/chloride unflagged; zero fractions
  (phi/pumpEff/etaII/hpEtaII/capF/heatCapF); sub-absolute-zero temps;
  eflh>8760 — all now flagged in the bilingual invalid banner with
  aria-invalid on the field.
- Drift sign unlabelled (net extraction cools) — labelled "+ = cooling"
  in KPI, rows and equations, both languages.
- COP ≤1 produced negative ground/boreholes — suppressed with warning.
- Flash default exceeded Carnot for the stated resource — Carnot
  warning added and defaults made plausible (x=0.05, w=450 → 900 kW);
  brine-outlet pinch warning added.
- Strict CSV: synthetic sample mislabelled after Analyse/edit; overflow
  values (1e999) accepted; invalid csvCp accepted and stale on change;
  header/field trimming; month 1.0/1e2 accepted; English "empty" error —
  all fixed (content-derived synthetic flag, isFinite + bounds, plain
  integer month, no trim, cp gate 0–20000 + live re-analyse, bilingual
  errors, textarea edits re-analyse).
- Export: CSV omitted csvRows; JSON turned NaN/Infinity into null;
  stale rows exported — fixed (csv_rows in CSV, non-finite as strings,
  re-analyse before export).
- Bilingual: equation boxes English-only; chart axis labels English;
  dashboard/M4 missing simplified tags; refs limits incomplete — fixed
  (eq-ar/eq-en toggle, bilingual axes, tags, refs additions).
- Accessibility: Sabouna replies not announced; no Escape/focus return;
  no aria-invalid; focus style — fixed (role=log aria-live, Escape,
  focus return, aria-invalid, :focus-visible).
- Charts: CSV chart stale on cp/resize; COP chart no operating point
  and near-sink blow-up; axis label overlap; Math.min.apply crash on
  very large CSV — fixed (loop min/max, current point, cap 15).
- Phone: sticky nav 3 rows/143px, tap targets <44px — fixed
  (horizontal-scroll nav, ≥44px targets, mobile backdrop-blur off,
  scroll-margin corrected).
- Performance: hero redrawn off-screen under blurred sections — fixed
  (IntersectionObserver pause, mobile blur off, resize debounce).
- Warnings: warn6 |drift| wording, warn7 chloride/negative-LSI,
  warn8 duplication, LSI ±∞ category/warning fallthrough — fixed.
- Log noise: language switch logged spurious CSV entries — silent
  re-analysis for init/language/resize.

## Re-check (5 testers A–E)

A calculations/validation: fixes confirmed; 5 minor edge items found
(LSI ±∞ warning, heatCapF=0, default flash warning, spurious flash
warning when qIn≤0, EN drift equation note) — all fixed after.
B CSV/export: mostly fixed; cp-overflow and stale synthetic status
found — fixed after (cp ≤20000, status cleared, textarea re-analyse).
C bilingual/Sabouna: 6/7 fixed; stale csvRows in Sabouna CSV answer —
fixed after. D animation/phone: 2 remaining (nav tap targets, nav
backdrop blur) — fixed after. E accessibility/charts: 1 minor
(aria-invalid matcher missed eflh>8760) — fixed after.
No re-check tester reported a blocking bug; coordinator re-ran
node --check (OK) and the DOM harness (14 KPIs, defaults unchanged)
after the final fixes.

## Not tested

- Real iPhone rendering/animation (Mortada's verdict pending, as usual).
- Live Sabouna general-question endpoint from this page in a real
  browser (payload/failure honesty code-reviewed; endpoint is the
  established live one).
- GitHub Pages serving (parent publishes; nothing claimed live here).
- Screen-reader announcement in a real AT; contrast computed only.
