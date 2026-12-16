# Claim-to-evidence index

The [supplement](Supplement_Correct_Decisions_Incorrect_Diagnostic_Reports.pdf) gives source locators, the timing assumptions, and the campaign protocol.

## Shared accounting and the component test

- [JobStatus.java](aosp-source/frameworks-base/JobStatus.android-17.0.0_r1.java) contains the reason mapping, shared-start overwrite, enqueue fallback, getter and eligibility check.
- [JobStatusTest.java](aosp-source/frameworks-base/JobStatusTest.android-17.0.0_r1.java) contains the seven upstream tests inspected by name. The [component patch](aosp-source/frameworks-base/monotonicity.diff) adds one separate characterization test.
- The [executed component evidence](component-tests/) contains the APK, source and test results. The explicit comparison uses 9 and 1 ms. The test separately checks 10 ms immediately before the overwrite and 1 ms afterward. Run `make verify-deep` to verify the archive and its source copies.

## Public API campaign

All paths below are relative to [the retained campaign](harness/campaigns/cp2a-r1-as-20260819T043340Z/).

| Question | Evidence |
| --- | --- |
| Which attempts qualified and why did acquisition stop? | `campaign-plan.json`, `campaign-result.json` and all 31 `runs/evidence*.json` records |
| Which software and configuration produced the results? | `provenance/source-snapshot/`, `provenance/production-source.sha256`, resolved manifests, runtime hashes and per-attempt APK digests |
| Which waits contributed to the reported durations? | Baseline and final readings, job histories and intervention timestamps in each raw record |
| Where are the measured durations and comparison bounds? | `runs/30_evidences.csv` and `runs/30_evidences_statistics.csv` |
| How do timing allowances affect the bounds? | `allowance_sensitivity.csv` and `table_values.csv` |

Run `make reanalyze` from the repository root. It uses the archived analysis scripts on temporary copies of the records. The [maintained harness](harness/README.md) documents the differences from the acquisition snapshot.

The public campaign used one configured boot. The final ranking concerns accumulated durations. Developer behavior and a public-API decrease were outside this experiment.
