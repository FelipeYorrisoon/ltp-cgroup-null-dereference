# LTP: Fix NULL Pointer Dereference in `tst_cg_require()`

This repository documents a bug analysis and upstream contribution to the [Linux Test Project (LTP)](https://github.com/linux-test-project/ltp).

The contribution fixes a NULL pointer dereference in `tst_cg_require()`, located in `lib/tst_cgroup.c`.

## Bug Overview

The issue occurred when `tst_cg_require()` received a controller name that was syntactically valid but not registered in LTP's static controller whitelist.

The function uses `cgroup_find_ctrl()` to look up the controller. When no matching controller is found, the lookup returns `NULL`.

Before the fix, the function accessed `ctrl->ctrl_name` before checking whether `ctrl` was `NULL`. This could cause a NULL pointer dereference and terminate the test with a segmentation fault instead of reporting the expected LTP test failure.

## Root Cause

The root cause was an incorrect ordering of operations:

1. The function attempted to access a member of the controller structure.
2. The controller lookup could have returned `NULL`.
3. No NULL check had been performed before the member access.

This violated a fundamental pointer-safety requirement in C: a pointer must be validated before dereferencing it.

## Fix

The fix moves the initialization of `base` and the cgroup v2 validation to after the NULL pointer check.

This ensures that an unavailable controller is detected before any attempt to access its structure members.

As a result, the function follows the expected LTP error-handling path and reports `TBROK` rather than triggering a segmentation fault.

## Upstream Contribution

| Item | Details |
|---|---|
| Project | Linux Test Project (LTP) |
| Source file | `lib/tst_cgroup.c` |
| Function | `tst_cg_require()` |
| Commit | [`34e7cdb6`](https://github.com/linux-test-project/ltp/commit/34e7cdb6bda690275cc862a7b60b148192c1f409) |
| Status | Merged upstream |
| Maintainer | Petr Vorel |

The fix was submitted to the LTP mailing list, reviewed, and merged upstream by maintainer Petr Vorel.

## Related Issue

The same NULL pointer dereference was reported in [LTP issue #1343](https://github.com/linux-test-project/ltp/issues/1343).

## Technical Takeaways

This contribution provided practical experience with:

- Debugging C code in a real open-source project.
- Understanding NULL pointer dereferences.
- Tracing function calls and return values.
- Identifying unsafe pointer access.
- Understanding LTP error-handling conventions.
- Preparing and submitting patches through a project's mailing list.
- Participating in upstream code review.

## Scope of This Repository

This repository is a technical record of the bug analysis and upstream contribution. It is not a fork or replacement for the Linux Test Project source code.

The official implementation and complete project history remain in the [LTP repository](https://github.com/linux-test-project/ltp).

## Repository Contents

- [Technical Bug Analysis](docs/bug-analysis.md) — Detailed explanation of the root cause, original code, and corrected implementation.
- [Upstream Patch](patches/0001-fix-null-pointer-dereference.patch) — Original patch merged into the Linux Test Project.
