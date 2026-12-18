# AOSP source inputs and component test

This directory contains the source material that differs from, or is necessary
to interpret, the pinned AOSP checkout. It is deliberately not a copy of the
entire AOSP tree. The resolved manifests identify every project and revision so
the full source can be obtained from AOSP.

## Pinned source behind the paper and supplement

The complete files below are byte-identical snapshots from the pinned
`frameworks/base` revision
`94b4c163b7dfe5ce3607f7bb8456f9573f7de57d`. The snapshots preserve
the line numbers cited in the paper and supplement so readers can inspect
the implementation without a full AOSP checkout.

- `AppStandbyController.android-17.0.0_r1.java`:
  `apex/jobscheduler/service/java/com/android/server/usage/AppStandbyController.java`
- `BatteryController.android-17.0.0_r1.java` and `IdleController.android-17.0.0_r1.java`:
  `apex/jobscheduler/service/java/com/android/server/job/controllers/{BatteryController,IdleController}.java`
- `JobStatusTest.android-17.0.0_r1.java`:
  `services/tests/mockingservicestests/src/com/android/server/job/controllers/JobStatusTest.java`
- `IJobScheduler.android-17.0.0_r1.aidl`:
  `apex/jobscheduler/framework/java/android/app/job/IJobScheduler.aidl`
- `JobScheduler.android-17.0.0_r1.java`:
  `apex/jobscheduler/framework/java/android/app/job/JobScheduler.java`
- `JobSchedulerImpl.android-17.0.0_r1.java`:
  `apex/jobscheduler/framework/java/android/app/JobSchedulerImpl.java`
- `JobSchedulerService.android-17.0.0_r1.java`:
  `apex/jobscheduler/service/java/com/android/server/job/JobSchedulerService.java`
- `JobStatus.android-17.0.0_r1.java`:
  `apex/jobscheduler/service/java/com/android/server/job/controllers/JobStatus.java`
- `PendingJobReasonsInfo.android-17.0.0_r1.java`:
  `apex/jobscheduler/framework/java/android/app/job/PendingJobReasonsInfo.java`
- `SparseLongArray.android-17.0.0_r1.java`:
  `core/java/android/util/SparseLongArray.java`
- `TimeUtils.android-17.0.0_r1.java`:
  `core/java/android/util/TimeUtils.java`

`SHA256SUMS` binds every snapshot. The sealed campaign's existing
`provenance/production-source.sha256` independently binds the campaign-recorded
`BatteryController.java`, `JobSchedulerImpl.java`, `JobSchedulerService.java`, and `JobStatus.java`
files. The idle controller snapshot supports source inspection. Its digest
comes from the pinned revision and is outside the original campaign plan.

## Evaluated image

`manifests/android-17.0.0_r1.xml` is the resolved baseline manifest.
`manifests/android-17.0.0_r1-plus-goldfish-overlay.xml` is the configured build
manifest. The only changed project is `device/generic/goldfish`:

- `goldfish/enable-automatic-power-modes.diff` is the complete delta;
- `goldfish/0001-enable-automatic-power-modes.patch` preserves its reviewable
  commit message;
- `goldfish/hotmobile-app-standby.bundle` is a thin bundle preserving the exact
  configured commit and branch tip. It requires the baseline Goldfish parent
  `296e55aa0244e8929e393e00e34471fef2a5d662`, which the baseline manifest
  identifies;
- `goldfish/lostboundaries_app_standby.xml` is the added resource file.

The resource sets the product-policy value used to enable App Standby and the
light- and deep-mode enable flags in `DeviceIdleController`; it does not by
itself place the device in either idle mode. It does not modify JobScheduler
accounting. The framework `JobStatus.java` snapshot is byte-identical to the
pinned `frameworks/base` r1 revision.

## Component test

The [patch](frameworks-base/monotonicity.diff) and
[executed test source](frameworks-base/JobStatusTest.monotonicity-variant.java)
correspond to the reported-decrease test in the [CP2A archive](../component-tests/).
The test-only commit has the pinned r1 revision as its parent. The pristine test
class and the two Android.bp files allow inspection of the changes and test wiring.

Verify the files from the artifact root with

```sh
(cd aosp-source && sha256sum -c SHA256SUMS)
```
