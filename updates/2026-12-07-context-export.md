---
date: 2026-12-07
source: NEERAJAN's context export (ChatGPT conversations, 5 Nov–7 Dec 2026) · status: unverified, needs review
note: result values replaced by placeholders (D-049); decisions moved to DECISIONS.md (P020-D-001…005)
---
# P020 — context export, 2026-12-07

## Timeline
- 2026-11-05 brief v0.2: report and workflow capture before 25 Dec; lead defines automation schedule.
- 2026-11-09 kick-off requested (joint P003/P020 acceptable); briefs review, Gantt (max 5 tasks), teamwide card update.
- Gantt (undated, starts 2026-11-02): pipeline documentation 16–24 Nov; independent-analysis comparison **Blocked**
  (no reason); new repository task undated. Weekly updates asked.
- 2026-11-17 report author supplied C/header files and `Fullcode.dll`; `archive/FullCodeA.m` proposed as comparison source.
- 2026-12-02 lead aimed to complete the October report that week (completion not confirmed).
- 2026-12-07 automation constraints discussed; request to data-storage contact drafted.
- Departure date: 25 Dec (P020 brief) vs 24 Dec (P003, 24 Nov); unconfirmed.

## Technical notes (confidential IP)
- Blinded global classifier: global calibration curve from the April study applied to the October study; inputs,
  outputs, coefficients and cutoffs not recorded.
- Related blind skin-tone classifier check on October short-calibration CSVs with fixed parameters, using the
  paper's PCA slope scale factor (value not recorded here) and the paper's coefficients, means and boundaries;
  {{R-05: participants, blind short-calibration check, n}}; no outcome recorded; relation to the report populations unclear.
- Report workflow: semi-automated; visual review per record, manual alignment of reference and predicted values into
  pairs; rules, tolerances, offsets and exclusion criteria not recorded.
- Proposed (not adopted): review-assisted import; field/unit/time checks; standard plots; flags for gaps, duplicate
  timestamps, flatlines; recorded alignment shifts with rationale; alignment from shared timestamps or independent
  events; large disagreements trigger review; never choose alignment by minimum ARMS; optional prescreening.
- Replay check proposed: automation reproduces the April-method pairing and ARMS with reviewable decisions.
- Data: LabVIEW files (reference blood gas), October wrist short-calibration CSVs; file structure stated not to vary,
  a session can span several files; whether formats differ between studies is unclear.
- Tools mentioned: LabVIEW, MATLAB (R2023b compatibility raised, relevance unconfirmed), C/header, DLL, GitHub,
  SharePoint, OneDrive. Automation language and runtime not chosen.

## Results (placeholders, values outside this repository)
| ID | Quantity | Population | Unit | Source |
|---|---|---|---|---|
| R-01 | ARMS, blinded global classifier | October cohort | % | brief v0.2 |
| R-02 | participants | October cohort | n | brief v0.2 |
| R-03 | ARMS, blinded global classifier | BDD submission cohort | % | brief v0.2 |
| R-04 | participants | BDD submission cohort | n | brief v0.2 |
| R-05 | participants | blind short-calibration check | n | classifier chat 2026-11-09 |

## Open questions and risks
| # | Question or risk | Owner (role) | Due |
|---|---|---|---|
| 1 | Why is the independent-analysis comparison blocked? | lead | — |
| 2 | What explains the ARMS difference (selection, classifier application)? | report author (findings) | report before 25 Dec |
| 3 | How are multiple files per session grouped and ordered; do formats differ between studies? | lead / data-storage contact | — |
| 4 | Will central storage include reference measurements and timestamps; how do device and reference clocks relate? | data-storage contact | — |
| 5 | Were study controls adequate; which alignment/exclusion judgments need human review? | lead / report author | before 25 Dec |
| 6 | Which revision produced the study DLL? | technical contact | — |
| 7 | Automation in the P003 repository or a new one (P020-D-004 vs D-005)? | lead | — |
| 8 | Can the workflow be captured before departure? | lead / report author | before 25 Dec |

## Actions
- Lead: agree report scope/schedule, shadowing, deliverables, Gantt, kick-off, weekly report; define automation schedule.
- Report author: complete October report before 25 Dec with April methods.
- Lead: compare independent analysis; document pipelines with author; create runtime-independent repository.
- Lead: ask data-storage contact for status, file specification, grouping, reference data and timestamp handling (not sent).

## Gaps
Kick-off outcome, report approval, handover completion, blocker reason, automation deadline; device and acquisition
configuration, exact April steps, classifier/exclusion details, thresholds, study DLL build; final file specification,
storage access, repository structure.
