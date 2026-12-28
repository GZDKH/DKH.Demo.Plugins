## 1. Local migration

- [x] 1.1 Pin SDK 11.0.101 and retarget the demo host, plugin and tests.
- [x] 1.2 Run Release build, tests and format verification. Verify the real
  plugin lifecycle, SQLite migration and persistence across restart.

## 2. CI and integration

- [x] 2.1 Pin the accepted shared templates and the matching SDK 11 image for
  required demo build, tests and format jobs.
- [ ] 2.2 Complete current-source qualification, review, required MR and
  main CI, and owned cleanup.

## 3. Host dependencies for #9

- [x] 3.1 Build, test and format against released packages. Verify existing and
  fresh SQLite databases, lifecycle and host-owned assemblies.
- [x] 3.2 Apply the proposed Platform update in isolation and repeat the build,
  tests and real host checks. Verify shared CI jobs and SDK image parity.
- [x] 3.3 Confirm source qualification, independent review, MR and protected
  main checks and owned cleanup in #9.
- [x] 3.4 Require the shared evidence check and verify rejection of a missing
  receipt without changing the existing build, test and format checks.
- [ ] 3.5 Verify the evidence job and prior checks in the reviewed MR and on
  protected main, then confirm cleanup under #9.
