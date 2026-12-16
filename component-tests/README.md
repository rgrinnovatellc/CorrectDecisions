# Reported-duration decrease

The [test patch](../aosp-source/frameworks-base/monotonicity.diff) adds one test to the 71 upstream methods in the pinned Android 17 r1 class. The production `JobStatus.java` stayed unchanged. The focal test passed alone and in the full class on one wiped CP2A boot. The full run recorded 68 passes, four pre-existing flag-conditioned assumption skips and zero failures or ignores. Both invocations installed the same archived test APK.

The fixtures were unregistered job records with no requested minimum latency. One returned 9, 10 and 1 ms at relative times 19, 20 and 21. The control skipped the duration query at 19 and still returned 10 and 1. The explicit decrease assertion compares 9 and 1. Separate assertions establish the 10-to-1 pair used in the paper.

The measured decrease is component evidence. The public API campaign measured a later over-count.

## Verification

Run `git lfs pull` and `make verify-deep` at the repository root. The verifier checks the original archive digest, runs the included verifier in a temporary directory and compares the archived Android sources and patch with the loose copies.

For direct inspection of the archive from the repository root, use

```sh
(cd component-tests && sha256sum -c SHA256SUMS)
name=hotmobile-monotonicity-r1-cp2a-20260820T000350Z
archive="$PWD/component-tests/$name.tar.gz"
out="$(mktemp -d)"
tar -xzf "$archive" -C "$out"
python3 -I "$out/$name/verify.py" "$archive"
```

The archive retains the historical filename `monotonicity`. Its `RESULT.json` summarizes the explicit comparison. The source in `provenance/source/monotonicity.patch` contains both time-20 checks.
