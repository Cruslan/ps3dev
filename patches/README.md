# PS3DEV Modular Patchsets

This directory contains minimal, single-purpose patchsets maintained for the `Cruslan/ps3dev` build pipeline. Upstream `ps3dev/PSL1GHT` and `ps3dev/ps3libraries` are fetched directly from upstream and patched in order during `./build-all.sh`.

All patches are standalone and kept intentionally terse so they stay easy to audit, rebase, and drop once upstream fixes the corresponding issue.

---

## Patch Index

### 1. `patches/PSL1GHT/` (Target: https://github.com/ps3dev/PSL1GHT, verified on `8f7a257`)

* **`0001-librsx-fix-rsxSetupContextData-pointer-overflow.patch`**: Casts `addr` to `uintptr_t` before adding `alignedSize` in `rsxSetupContextData` (`const u32*` arithmetic scaled by 4x).
* **`0002-librsx-fix-rsxSetUserCallback-opd32.patch`**: Converts the callback via `__get_opd32(cb)` and mirrors it to `gGcmContext->callback` when initialized.
* **`0003-librsx-fix-SetVertexProgramConstants-offset.patch`**: Reads the second 16-float burst from `&value[16]` instead of `value` and copies `rest` via `RSX_MEMCPY`.
* **`0004-librsx-remove-duplicate-viewport-offset.patch`**: Drops the duplicate `NV40TCL_VIEWPORT_OFFSET` packet in `SetViewport` (`24` → `15` words).
* **`0005-librsx-set-fp-allowtex-and-bound-texcoords.patch`**: Bounds the texcoord loop to `i < 8` and sets `allowTex` (bit 15 / `0x8000`) when `fp->texCoordsInputMask` is non-zero in `LoadFragmentProgramLocation`.
* **`0006-librsx-fix-ResetCommandBuffer-sync-timeout.patch`**: Resolves the real jump offset via `gcmAddressToOffset`, flushes before waiting, bounds the spin loop (`100000`), adds `__sync()`, and rewinds `context->current = context->begin`.
* **`0007-rsx-add-GCM_TEXTURE_FORMAT_A8L8.patch`**: Adds `#define GCM_TEXTURE_FORMAT_A8L8 24` in `gcm_sys.h` (already referenced by upstream doxygen).
* **`0008-vdec-fix-vdecH264Info-layout.patch`**: Aligns `vdecH264Info` (`_pad0`, `s16 pic_order_count[2]`, `ccDataLength`, `ccData`, `reserved`).

*(Upstream `8f7a257` already fixed `rsxContextCallback` clobbers in `rsx_function_macros.h` and `SetTimeStamp` using `GCM_ZPASS_PIXEL_CNT`, and replaced `tools/cgcomp` with `tools/rsx-cgc`.)*

### 2. `patches/ps3libraries/` (Target: https://github.com/ps3dev/ps3libraries)

* **`0001-tiny3d-enforce-mstrict-align.patch`**: Enforces `-mstrict-align` in `tiny3d/lib/Makefile` to prevent unaligned 64-bit `stdx` hardware alignment traps on Cell PPE RSX I/O memory.

---

## How to Apply Manually

```bash
# In PSL1GHT checkout:
git apply /path/to/patches/PSL1GHT/*.patch

# In ps3libraries checkout:
git apply /path/to/patches/ps3libraries/*.patch
```
