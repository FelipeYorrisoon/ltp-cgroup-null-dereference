# LTP: Fix NULL Pointer Dereference in tst_cgroup

This repository documents a fix for a NULL pointer dereference in the Linux Test Project (LTP).

The issue occurs in `tst_cg_require()` when an unknown controller is provided. The fix prevents the function from dereferencing a NULL pointer in this situation.

## Contribution

- **Project:** Linux Test Project (LTP)
- **File:** `lib/tst_cgroup.c`
- **Commit:** `9a1c2108b`
- **Fix:** Prevent NULL pointer dereference when an unknown controller is provided.
