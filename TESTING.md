# Release verification

This report covers the v1.0 package prepared on 22 December 2026. File and
startup checks below were performed during packaging; they are not a claim
that every gameplay route has been tested.

## Completed checks

- Inspected the supplied Windows ZIP and retained its runtime files and
  third-party notices.
- Compared the 244 copied source files with their archive entries:
  **243 are byte-for-byte unchanged**. The descriptive wording in
  `ThirdParty/ASSET-CREDITS.md` was generalized to remove internal naming;
  creator, asset, source, attribution, and licence information remain.
- Confirmed the executable, Unity data/runtime folders, D3D12 folder,
  crash handler, UnityPlayer, storage DLLs, LICENSE, and ThirdParty folder
  are present.
- Launched the game from a disposable copy. It initialized Unity
  6000.6.11f1, created a Direct3D 11 device, initialized input, and remained
  running for 20 seconds. The process was then stopped intentionally.
- Reopened the final ZIP and compared all 245 entries with the prepared
  release folder. Paths, sizes, and SHA-256 checks matched.

## Not performed

- No full campaign playthrough or human playtest was conducted while
  preparing this package.
- Automated gameplay suites were not rerun against the packaged copy.
- The smoke test does not verify every scene, control, save/resume path,
  or hardware configuration.

The supplied development notes identify first-time-player usability,
physical-controls, headphone/speaker, second-GPU, and extended Overtime
checks as outstanding. These remain unverified for this release package.

## Package details

- Archive: `Luna-and-the-Lost-Light-Afterfall-v1.0-Windows.zip`
- Size: 282,871,397 bytes (269.8 MiB), below GitHub's 2 GB per-file limit
- SHA-256: `319727B0B3ABC85E512BB1D6A27F68D1299422950CAE3BC1194E6BAF8E94185B`
