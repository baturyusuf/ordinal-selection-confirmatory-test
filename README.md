# Confirmatory test of a certified endpoint-recall floor for ordinal model selection

This repository is the public registration of a confirmatory study. It was published **before any
model of the study was fitted**. It holds the protocol, the code, the configuration and SHA-256 records
of every input; it holds no data.

## The question

When a model for an ordinal outcome is selected subject to a floor on the recall of the two endpoint
classes, the floor is checked on validation data. With few endpoint cases the check is optimistic:
a selected model that met the floor on validation data often misses it on new data. The certified
rule (R7) accepts a candidate only if a Clopper–Pearson lower confidence bound for each endpoint
recall, with a cluster design-effect adjustment and a Bonferroni split over the candidates, exceeds
the floor. In earlier, exploratory work R7 lowered the rate of false floor claims from 11.8% to 2.6%
without lowering endpoint recall. This study tests that on nine sources that played no part in its
development.

**Primary hypotheses** (R7 versus the uncertified floor R3, Section 5 of the protocol):
- **C1** fewer false floor claims (bootstrap interval over sources below zero),
- **C2** no loss in the smaller endpoint recall,
- **C3** a small cost in quadratic weighted kappa.

R7 is called confirmed only if all three are supported.

**A new rule as a secondary analysis (S10).** The certified threshold shift (R10) keeps every candidate
and shifts its decision rule towards the endpoint classes by the smallest amount whose endpoint recalls
are certified, testing the shifts in a fixed sequence so that the search costs no extra confidence.
It was developed on the earlier data and is tested here for the first time on new sources.

## Contents

| Path | Content |
|---|---|
| `stage3c/PROTOCOL_3C.md` | The protocol: sources, eligibility, features, design, rules, hypotheses, reporting |
| `stage3c/config_3c.json` | Candidate grid, seeds, caps, rule parameters |
| `stage3c/fetch_3c.py` | Downloads the source files and records their hashes |
| `stage3c/data_3c.py` | Raw files → analysed tables (targets, groups, features, row cap) |
| `stage3c/run_3c.py` | Eligibility checks, splits, freeze, fitting, assembly |
| `stage3c/analyze_3c.py` | Selection rules, primary and secondary hypotheses |
| `stage3c/shift_rule.py` | The certified threshold shift R10 and its plug-in counterpart R11 |
| `stage3/ecs.py` | The selection rules R1–R9, including the certified rules |
| `novelty/shift_dev_3a.py` | Development of R10 and R11 on the earlier stored predictions |
| `stage3/PROTOCOL_3AB.md` | Definitions of the rules (sealed earlier protocol) |
| `stage3c/RAW_MANIFEST_3C.json` | URL, size and SHA-256 of every downloaded file |
| `stage3c/PREPARATION_3C.json` | Label counts, group counts and feature missingness of each table |
| `stage3c/AUDIT_3C.json` | Eligibility result, table and split hashes for each task |
| `stage3c/FREEZE_3C.json` | SHA-256 of every frozen file and the runtime versions |

## Code from the original study

The candidates, preprocessing, Frank–Hall decomposition, nested grouped splits and metrics are the
code of the original study, imported read-only and hashed in `FREEZE_3C.json`:
- `y1:` files: `research/ordinal_selection_y1/` of
  [baturyusuf/XAI-thesis-work-1](https://github.com/baturyusuf/XAI-thesis-work-1) at tag `compstat-v2`;
- `m5:` files: `research/ordinal_selection_y1/validation_m5/` of the same tag;
- the proportional-odds model and the common preprocessor come from a source snapshot listed with its
  hashes in `SOURCE_MANIFEST.json` of that folder.

## Data

All sources are public. Their terms are listed in the protocol (Section 1.2). Raw files and analysed
tables are not redistributed here; `fetch_3c.py` downloads them and `RAW_MANIFEST_3C.json` lets anyone
check that the same files were used.

## Results

All 10,368 fits completed after the registration. The full report of every hypothesis is in
[`stage3c/RESULTS_3C.md`](stage3c/RESULTS_3C.md); the numbers are in `stage3c/out/results_3c.json`.
The registered files above are unchanged (tag `prereg-v1`).

- **Primary: the certified floor (R7) was confirmed.** Floor claims that failed on the outer test folds
  fell from 13.7% (19 of 139) to 1.1% (1 of 88); the source-bootstrap 95% interval of the difference was
  −0.209 to −0.052 (C1). The smaller endpoint recall rose by 0.011 (0.004 to 0.018; C2), at a median
  QWK cost of 0.000 and a largest cell cost of 0.021 (C3). The certified floor was also confirmed on
  the tables reduced to 1,000 rows.
- **Secondary: the certified threshold shift (R10)** was certified in 81% of the decisions (R7: 41%),
  2 of its 175 claims failed (1.1%), and it raised the smaller endpoint recall over R7 by 0.105 (0.057 to
  0.154). Its mean QWK was 0.313, against 0.340 for QWK selection; its largest cell cost relative to
  R7 was 0.141, so its comparison with R3 on criteria C1–C3 failed on C3.
- Two secondary predictions were not supported: V2b (weighted training lowered the recall of a rarest
  endpoint in 4 of 128 comparisons, by at most 0.014) and H-PC2.

**Deviation:** The assembly of the fitted blocks used `assemble_3c.py` instead of
`run_3c.py assemble` ([`stage3c/DEVIATIONS_3C.md`](stage3c/DEVIATIONS_3C.md)). Single-precision
probability rows were renormalized before the original objective scores. Argmax decisions, and therefore
all selection rules, are unchanged.
