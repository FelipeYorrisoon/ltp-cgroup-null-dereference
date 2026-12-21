# Technical Analysis: NULL Pointer Dereference in `tst_cg_require()`

## 1. Context

This analysis documents a NULL pointer dereference identified and fixed in the Linux Test Project (LTP), in `lib/tst_cgroup.c`, inside the `tst_cg_require()` function.

The function uses `cgroup_find_ctrl()` to locate a controller by name. If the controller is not registered in LTP's controller list, the lookup can return `NULL`.

## 2. Original Code (BEFORE)

The original implementation initialized `base` by accessing `ctrl->ctrl_name` before checking whether `ctrl` was NULL.

```c
struct cgroup_ctrl *const ctrl = cgroup_find_ctrl(ctrl_name, 1);
struct cgroup_root *root;
int base = !strcmp(ctrl->ctrl_name, "base");

if (base && options->needs_ver != TST_CG_V2)
    tst_brk(TCONF, "Base control only support needs_ver TST_CG_V2!");

if (!ctrl) {
    tst_brk(TBROK, "'%s' controller is unknown to LTP", ctrl_name);
    tst_brk(TBROK, "Calling %s in cleanup?", __func__);
    return;
}
```

### Problem

If `cgroup_find_ctrl()` returns `NULL`, the expression below dereferences an invalid pointer:

```c
ctrl->ctrl_name
```

The NULL check occurs too late to prevent the invalid access.

This can cause undefined behavior and typically results in a segmentation fault.

## 3. Corrected Code (AFTER)

The correction declares `base` without initializing it and moves its initialization until after the NULL check.

```c
struct cgroup_ctrl *const ctrl = cgroup_find_ctrl(ctrl_name, 1);
struct cgroup_root *root;
int base;

if (!ctrl) {
    tst_brk(TBROK, "'%s' controller is unknown to LTP", ctrl_name);
    tst_brk(TBROK, "Calling %s in cleanup?", __func__);
    return;
}

base = !strcmp(ctrl->ctrl_name, "base");

if (base && options->needs_ver != TST_CG_V2)
    tst_brk(TCONF, "Base control only support needs_ver TST_CG_V2!");
```

### Why the Fix Works

The function now validates the pointer before accessing its members.

The execution order is:

1. Search for the controller.
2. Check whether the returned pointer is NULL.
3. Report the error through LTP's `TBROK` mechanism if the controller is unknown.
4. Access `ctrl->ctrl_name` only when the pointer is valid.
5. Perform the cgroup v2 validation.

This prevents the NULL pointer dereference in this code path.

## 4. Upstream Reference

- **Project:** Linux Test Project (LTP)
- **File:** `lib/tst_cgroup.c`
- **Function:** `tst_cg_require()`
- **Commit:** [34e7cdb6](https://github.com/linux-test-project/ltp/commit/34e7cdb6bda690275cc862a7b60b148192c1f409)
- **Issue:** [LTP #1343](https://github.com/linux-test-project/ltp/issues/1343)
- **Reviewed-by:** Petr Vorel

The original patch is preserved in [`patches/0001-fix-null-pointer-dereference.patch`](../patches/0001-fix-null-pointer-dereference.patch).

## 5. Lessons Learned

This contribution demonstrates practical experience with:

- Pointer safety in C.
- NULL pointer dereference analysis.
- Function return-value validation.
- Control flow and error handling.
- Reading and modifying an established open-source codebase.
- Preparing and submitting patches for upstream review.
