# Claim-to-evidence index

The [supplement](Supplement_Correct_Decisions_Incorrect_Diagnostic_Reports.pdf) gives source locators, the timing assumptions, and the campaign protocol.

## Shared accounting and the component test

- [JobStatus.java](aosp-source/frameworks-base/JobStatus.android-17.0.0_r1.java) contains the reason mapping, shared-start overwrite, enqueue fallback, getter and eligibility check.
- [JobStatusTest.java](aosp-source/frameworks-base/JobStatusTest.android-17.0.0_r1.java) contains the seven upstream tests we inspected, whose names contain `PendingJobReasonStats`. The [component patch](aosp-source/frameworks-base/monotonicity.diff) adds one separate characterization test.
- The [executed component evidence](component-tests/) contains the APK, source and test results. The explicit comparison uses 9 and 1 ms. The test separately checks 10 ms immediately before the overwrite and 1 ms afterward. Run `make verify-deep` to verify the archive and its source copies.

## Source-derived results

- Table 1, the two waiting histories with identical getter inputs, the query-gap condition and the `DEVICE_STATE` example follow from the reason mapping (lines 2415 to 2487), the updater (2688 to 2714) and the getter (2721 to 2759) in [JobStatus.java](aosp-source/frameworks-base/JobStatus.android-17.0.0_r1.java). The supplement gives Table 1's call sequence.
- Table 2 compares the pinned getter with the old getter, which omitted ongoing waiting time. AOSP commit [`c98cdae70252`](https://android.googlesource.com/platform/frameworks/base/+/c98cdae70252ab561e675928275deb7ca87c6f66) corrected it. The proposed query extends the test at lines 1890 to 1931 of [JobStatusTest.java](aosp-source/frameworks-base/JobStatusTest.android-17.0.0_r1.java). The supplement derives when a query reveals this omission.

## Public API campaign

All paths below are relative to [the retained campaign](harness/campaigns/cp2a-r1-as-20260819T043340Z/).

| Question | Evidence |
| --- | --- |
| Which attempts qualified and why did acquisition stop? | `campaign-plan.json`, `campaign-result.json` and all 31 `runs/evidence*.json` records |
| Which software and configuration produced the results? | `provenance/source-snapshot/`, `provenance/production-source.sha256`, resolved manifests, runtime hashes and per-attempt APK digests |
| Which waits contributed to the reported durations? | Baseline and final readings, job histories and intervention timestamps in each raw record |
| Where are the measured durations and comparison bounds? | `runs/30_evidences.csv`, `runs/30_evidences_statistics.csv` and `table_values.csv` |
| How do timing allowances affect the bounds? | `allowance_sensitivity.csv` |

Run `make reanalyze` from the repository root. It uses the archived analysis scripts on temporary copies of the records. The [maintained harness](harness/README.md) documents the differences from the acquisition snapshot.

The public campaign used one configured boot. The final ranking concerns accumulated durations. Developer behavior and a public-API decrease were outside this experiment.
