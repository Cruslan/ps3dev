# PS3DEV Modular Patchsets

This directory contains minimal, single-purpose patchsets maintained for the `Cruslan/ps3dev` build pipeline. Upstream `ps3dev/PSL1GHT` and `ps3dev/ps3libraries` are fetched directly from upstream and patched in order during `./build-all.sh`.

All patches are standalone and kept intentionally terse so they stay easy to audit, rebase, and drop once upstream fixes the corresponding issue.

---

## Patch Index

### 1. `patches/PSL1GHT/` (Target: https://github.com/ps3dev/PSL1GHT, verified on `7e9a836`)

* **`0004-librsx-remove-duplicate-viewport-offset.patch`**: Drops the duplicate `NV40TCL_VIEWPORT_OFFSET` packet in `SetViewport` (`24` → `15` words).
* **`0005-librsx-set-fp-allowtex-and-bound-texcoords.patch`**: Bounds the texcoord loop to `i < 8` and sets `allowTex` (bit 15 / `0x8000`) when `fp->texCoordsInputMask` is non-zero in `LoadFragmentProgramLocation`.
* **`0006-librsx-fix-ResetCommandBuffer-sync-timeout.patch`**: Resolves the real jump offset via `gcmAddressToOffset`, flushes before waiting, bounds the spin loop (`100000`), adds `__sync()`, and rewinds `context->current = context->begin`.
* **`0007-rsx-add-GCM_TEXTURE_FORMAT_A8L8.patch`**: Adds `#define GCM_TEXTURE_FORMAT_A8L8 24` in `gcm_sys.h` (already referenced by upstream doxygen).

*(Previously carried patches dropped as upstreamed: `0001` & `0002` via `PSL1GHT#208`, `0003` via `PSL1GHT#205`, `0008` via `PSL1GHT#209`. Upstream `PSL1GHT#219` added global `-mstrict-align` and was subsequently reverted in `13f0e0f5`. Upstream also fixed `rsxContextCallback` clobbers in `rsx_function_macros.h` and `SetTimeStamp` using `GCM_ZPASS_PIXEL_CNT`, and replaced `tools/cgcomp` with `tools/rsx-cgc`.)*

### 2. `patches/ps3libraries/` (Target: https://github.com/ps3dev/ps3libraries)

*(No active patches. `0001-tiny3d-enforce-mstrict-align.patch` was dropped because upstream `wargio/Tiny3D#19` (`f4ff6394`) fixed unaligned RSX vertex/fragment writes using `volatile` pointers without requiring `-mstrict-align`, and `#20` (`677d74e1`) double-buffered RSX vertex memory.)*

---

## How to Apply Manually

```bash
# In PSL1GHT checkout:
git apply /path/to/patches/PSL1GHT/*.patch
```
