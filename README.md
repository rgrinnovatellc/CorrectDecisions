# Correct Decisions, Incorrect Diagnostic Reports

[Read the supplement (PDF)](Supplement_Correct_Decisions_Incorrect_Diagnostic_Reports.pdf) · [Find the evidence for each claim](CLAIMS.md) · [Reproduce the experiments](REPRODUCE.md)

This repository accompanies the study of Android 17 JobScheduler's waiting-time reports. It contains the harness, probe application, evaluation records and the inputs needed to check the results.

## Check the reported results

Clone the repository with Git LFS installed. From the repository root, run

```sh
git lfs pull
make verify-deep
make reanalyze
```

Use Linux with Git, Git LFS, GNU Make, GNU tar and Python 3.12 or newer. The checks run offline once the files are present. They require no Android SDK, emulator or AOSP checkout. A source ZIP may contain only a pointer for the component archive.

- `make verify-deep` checks the release inventory, the sealed campaign, the probe APK and sources, the pinned Android files and the component test's own evidence bundle.
- `make reanalyze` recomputes 28 checks for each of 31 attempts and compares four regenerated outputs byte for byte with the archived CSV files.
- `make all` runs both.

Run these commands on a clean copy. A new build or campaign adds files outside the release inventory. Follow [the reproduction guide](REPRODUCE.md) in a separate working copy for new experiments.

## Evidence

| Location | What to inspect |
| --- | --- |
| [Harness](harness/) | Scripts for running, analyzing and sealing a campaign |
| [Probe application](probe-app/) | App sources, build files and the APK installed in all 31 attempts |
| [Campaign](harness/campaigns/cp2a-r1-as-20260819T043340Z/) | Fixed plan, all raw records, source snapshots, provenance, statistics and timing bounds |
| [Component test](component-tests/) | Executed Android 17 r1 test, APK, results and internal verifier |
| [Android source inputs](aosp-source/) | Pinned source files, manifests, product configuration change and test patch |

The component test recorded a decrease from 10 ms to 1 ms under a test clock. The public API experiment measured the overcount after both battery waits ended. It included 30 qualifying attempts on one configured emulator boot. Attempt 15 remains in the dataset with its 2 ms baseline.

The public repository includes the recorded hashes of the emulator image and its ZIP members, but not the image itself. A fresh emulator campaign requires the complete Android build output. The retained records include original build paths and emulator identifiers.

See [licensing and attribution](LICENSES/README.md) for the project code, data, documentation and upstream material.
