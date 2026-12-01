# device_itel_S666LN-kernel

Kernel-adjacent artefacts for the itel RS4 (S666LN, MT6789 / Helio G99).

**Branch `seventeen` (Android 17): the RS4 runs a 6.12 kernel** (android16-6.12, KMI generation 5, the
same generation as every other MT6789 phone on Android 16), with its MediaTek modules **built from
source** wherever source exists. The 5.10 artefacts of the older branches are gone from this branch.

```
prebuilt/Image.gz            6.12.38-Ujang-X-Hinojoburi, the vanilla build (no root)
prebuilt/vmlinux.symvers     its exported-symbol CRCs, read by the build-time KMI gate
prebuilt/kernel.config       provenance only
prebuilt/IMPORTED            where it came from, sha256 of the three and of the zram pair
dtb/mt6789.dtb               183,977 B, MediaTek dt_table (sha256 dc8a7c3d...)
dtbo.img                     107,918 B (sha256 55cf6f03...; the dt_table of the 8 MiB aeacc6ef image the
                                         phone runs, its zero padding cut so the build's AVB footer fits)
modules/vendor_boot/         201 .ko, modules.load 201 / modules.load.recovery 201
modules/vendor_dlkm/          98 .ko, modules.load 73 (the rest are loaded by vendor rc triggers)
```

## Kernel

[`itel-rs4-kernel`](https://github.com/riza220201/itel-rs4-kernel), branch `6.12` (Kleaf, Neutron clang),
`./build.sh vanilla`, imported by the device tree's `import-kernel.sh`. The import refuses a kernel
unless both module sets below resolve every import against its `vmlinux.symvers`. The ROM never
compiles a kernel; without `prebuilt/` the device tree stops the build.

🔴 `modules/vendor_dlkm/zram.ko` and `zsmalloc.ko` come from **the same kernel build** as `Image.gz`.
The kernel enforces `MODULE_SIG_PROTECT`: an unsigned `zram.ko`, or one signed by any other build
(each build signs with a fresh key), is refused (`Protected symbol: kernel_read_file_from_path
(err -13)`) and the phone runs without zram. `import-kernel.sh` copies the pair with the Image and
refuses a pair whose vermagic is not the Image's.

## Modules

Every module set was booted on the phone before it came here: `vendor_boot` is the first stage of
probe 16 without its debug guard, `vendor_dlkm` is the gz3 image with the vanilla build's zram pair.
A census by sha256 (debug info stripped the same way on both sides) against the providers:

| set | built from MediaTek's 6.12 source (Kleaf, A175F drop + RS4 items) | other |
|---|---|---|
| vendor_boot (201) | 176 | 2 GKI `system_dlkm`, 2 HOT 60 Pro+ 6.12 vendor_dlkm, 2 HOT 60 Pro+ 6.12 GKI first-stage (`reboot-mode`, `syscon-reboot-mode`: our 6.12 config builds no driver for the DT `syscon-reboot-mode` node, so reboot reasons never reached LK — "reboot recovery/bootloader" booted the system); 19 not matched by this census: Transsion first-stage binaries (`tran_*`, `tkv*`, `opsMediator`, `sd_tray`), GKI in-tree helpers (`drm_display_helper`, `drm_dma_helper`, `kfifo_buf`, `industrialio-triggered-buffer`, `phy-generic`) and `mediatek_drm_v1` |
| vendor_dlkm (98) | 85 | 4 camera + 2 fingerprint modules from the RS4's own sources, 2 HOT 60 binaries, `zram`/`zsmalloc` (kernel build); 3 not matched by this census (`mtk-vcodec-common`, `mtk-vcodec-dec`, `thermal-generic-adc`) |

Transsion binaries are used only where no source exists.

## KMI

6.12 has no `module_layout` symbol. The gate (`kmi-gate.py` in the device tree, run by the
build and by `import-kernel.sh`) resolves every import of every module, including 6.12's
`__version_ext_*` long-name records, against the kernel and against the other modules'
exports, and checks every vermagic is `6.12.38-*`:

```
vendor_boot  201 modules · 11,494 imports · problems 0
vendor_dlkm   98 modules ·  6,845 imports · problems 0 (vendor_boot loaded)
```

A module with a wrong CRC is refused at load time, and first-stage init loads strictly: one
refusal in `vendor_boot` is a boot loop, while the build itself succeeds. Re-read these counts
from a gate run rather than carrying them forward.

## Load order

`modules.load` is not the module list: `BOARD_*_KERNEL_MODULES_LOAD` must be set from it
explicitly, or the build loads every module in wildcard order (on 5.10 that put the watchdog
driver late enough for an AP watchdog reset at ~5 s).

## License

Blobs are MediaTek's and Transsion's. Modules built from source: GPL-2.0, sources as above.
Repo scaffolding: Apache-2.0.
