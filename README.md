# device_itel_S666LN-kernel

Kernel-adjacent artefacts for the itel RS4 (S666LN, MT6789 / Helio G99).

**Branch `seventeen` (Android 17): the RS4 runs a 6.12 LTS kernel** (`android16-6.12-lts`, 6.12.121,
KMI generation 7), with its MediaTek, GKI, and Transsion/RS4 modules **built from source** (with the
one exception of the RS4 5.10 `hi5022q` / `gc08a8` camera sensor code binary-grafted into the
source-built `imgsensor_isp6s.ko`). The 5.10 artefacts of the older branches are gone from this branch.

```
prebuilt/Image.gz            6.12.121-Ujang-X-Hinojoburi, the vanilla build (no root)
prebuilt/vmlinux.symvers     its exported-symbol CRCs, read by the build-time KMI gate
prebuilt/kernel.config       provenance only
prebuilt/IMPORTED            where it came from, sha256 of the three and of the zram pair
dtb/mt6789.dtb               183,977 B, MediaTek dt_table (sha256 dc8a7c3d...)
dtbo.img                     107,962 B (sha256 ef97c2da...): the stock dt_table (55cf6f03..., the 8 MiB
                                         aeacc6ef image with its zero padding cut so the build's AVB footer
                                         fits) plus one property for USB OTG, see below
modules/vendor_boot/         188 .ko, modules.load 188 / modules.load.recovery 188
modules/vendor_dlkm/         104 .ko, modules.load 80 (the rest are loaded by vendor rc triggers)
```

## dtbo.img: USB OTG power

On 6.12, MediaTek's `extcon-mtk-usb` switches the port's 5 V on (on the TCPC's source-VBUS event) only through the
regulator named by its node's `vbus-supply`; without one it silently does nothing, and the 6.12 dual-role musb
gets the dummy regulator. The 5.10 kernel looked `usb-otg-vbus` up by name, so the stock DTBO never needed the
link, and OTG devices got no power on 6.12. `dtbo.img` is the stock overlay with one property added to the
`extcon_usb` fragment (and its local fixup), pointing at the SC8950 charger's `usb-otg-vbus` regulator:

```
fdtput -t x entry.dtb /fragment@46/__overlay__ vbus-supply 6b                    # otg_vbus
fdtput -t x entry.dtb /__local_fixups__/fragment@46/__overlay__ vbus-supply 0
```

Tested on the phone: a USB flash drive powers up, enumerates and mounts on hot-plug, and is released on unplug;
USB to a PC (adb, charging) is unchanged. A device already plugged in while the phone boots was not powered,
because the TCPC asks for VBUS before `extcon_usb` has probed (it waits for the charger driver); the module set
from `8dabe81` turns VBUS on at extcon probe when the TCPC is still waiting for it (to be proven on Build 15).

## Source

Everything in `prebuilt/` and `modules/` is built from
[`kernel_itel_S666LN`](https://github.com/riza220201/kernel_itel_S666LN) (`seventeen`): the 6.12.121 kernel tree with
the MediaTek / RS4 module sources and its `rs4/` build scripts (`rs4/build-all.sh`: pinned Kleaf workspace, Neutron
clang 06092026, MediaTek's `mgk_64_k612` modules, the KMI gate). This set is `rs4/build-all.sh`'s output at the
commit `prebuilt/IMPORTED` names, unchanged. Rebuilding that commit gives the same binaries except where every build
differs by design (measured on the 6.12.119 set):

```
kernel.config, vmlinux.symvers        byte-identical
modules                               byte-identical (after llvm-strip --strip-debug, as shipped), except:
12 in-tree modules                    .BTF (type ids relative to the base vmlinux)
zram.ko, zsmalloc.ko, Image.gz        the module signature / build paths (fresh key per build)
imgsensor_isp6s.ko                    byte-identical after the camera graft (see Modules)
```

The binaries here are the ones the phone was tested with; a new kernel change is built with `rs4/build-all.sh`,
tested on the phone, and then replaces them as one set. In the current set (`3687fa8be`) the kernel is that of
`8dabe81`; `tcpc_class` in `vendor_boot` and a number of `vendor_dlkm` modules changed or are new (see "Charging, FPSGO,
video, NFC and vibration").

## Kernel

Kleaf + Neutron clang (`rs4/build-kernel.sh`; the same recipe as
[`itel-rs4-kernel`](https://github.com/riza220201/itel-rs4-kernel) `./build.sh vanilla`), imported by the device tree's
`import-kernel.sh`. The import refuses a kernel unless both module sets below resolve every import against its
`vmlinux.symvers`. The ROM never compiles a kernel; without `prebuilt/` the device tree stops the build.

🔴 `modules/vendor_dlkm/zram.ko` and `zsmalloc.ko` come from **the same kernel build** as `Image.gz`.
The kernel enforces `MODULE_SIG_PROTECT`: an unsigned `zram.ko`, or one signed by any other build
(each build signs with a fresh key), is refused (`Protected symbol: kernel_read_file_from_path
(err -13)`) and the phone runs without zram. `import-kernel.sh` copies the pair with the Image and
refuses a pair whose vermagic is not the Image's.

## Modules

Every module set was booted on hardware before being packaged here: `vendor_boot` carries 188 first-stage
modules (MediaTek + in-tree GKI helpers including `reboot-mode` / `syscon-reboot-mode`; the 13 sourceless
Transsion telemetry binaries from 6.12.38 are dropped), and `vendor_dlkm` carries 104 modules (80 loaded
at early-init via `modules.load`, the rest on vendor rc triggers; includes source-built `snd-soc-fs1599`,
`tran_fp_v2`, `rs4_tee_sched`, `flashlights-ocp81375`, `camera_eeprom`, `thermal-generic-adc`, `pn553`, `aw862xx_haptic`, the
vanilla-signed `zram`/`zsmalloc` pair, and `imgsensor_isp6s` with the RS4 5.10 sensor drivers grafted).

### Charging, FPSGO, video, NFC and vibration

- **45 W charging.** The stock itel brick speaks a Richtek protocol over D+/D-. `rs4_rfc_ta` is the driver for it,
  `sc8548_charger` detects the adapter and bridges to it, and `mtk_pep50` runs the charge with the limits of the stock
  overlay (temperature, screen on) and at most 4.50 V (stock: 4.53 V). `mtk_charger_framework` gets one fix for the
  input-current limit of other chargers. Measured with that brick, starting at 76 %: 9.2 V, up to 3.6 A into the
  battery, battery at most 41.4 °C. From 11 %, screen on: 11 → 48 % in 25 minutes at about 3.7 A into the battery,
  until the battery reached 45 °C (the stock limit).
- **USB-PD PPS charging.** A 30 W PPS charger of another make holds its fast-charging contract: `tcpc_class` survives status requests that
  collide with the charger's alerts, `mtk_pep50` keeps PPS's 1 A floor, and `mtk_charger_framework` falls back to 5 V instead of
  stopping at 9 V. Seven minutes without a reset, from 81 to 86 %. Not tested: below 50 %, other chargers.
- **H.264 recording.** `mtk-vcodec-enc` reads the QP limits per picture type, as the video service sends them; before, about every second
  start of the service recorded at the worst quality.
- **50 MP.** The rear camera's part of `imgsensor_isp6s` offers the unbinned 8192x6144 readout. It needs the `libmtkcam_metastore` and
  `libcam.halsensor` of the vendor tree; without the latter RAW photos are three quarters empty.
- **Fast charging comes back after a stop.** When `mtk_pep50` stops (battery temperature, unplug) and nobody talks to the
  brick for a while, the brick leaves its protocol mode; `rs4_rfc_ta` now notices the unanswered transfers and repeats the
  D+/D- handshake, so fast charging resumes without a replug. `mtk_pep50` also finishes its stop on a board with one
  divider charger: before, it gave up at the missing second one, left the SC8548 enabled, and Android kept showing a
  connected charger after an unplug.
- **FPSGO.** `mtk_fpsgo_v3`, `mtk_perf_ioctl`, `mtk_cm_mgr_legacy_v1`, `mtk_cm_ipi_legacy_v1`. It needs the frame events
  that a patched `libgui` sends; without them it stays idle.
- **Hardware VP9.** `mtk-vcodec-dec` (with `-common` and `-enc`, which share its header) numbers the decoders like the vendor's
  `v3avpud`. Before, VP9 was opened as VP8 and failed, so YouTube stalled and fell back to H.264.
- **NFC.** `pn553` is NXP's driver for the PN557 (`/dev/pn553`) with itel's changes, built from source; for 5.10 the same
  source compiles into the code of the stock module.
- **Vibration.** `aw862xx_haptic` is the Awinic driver for the LRA (`/sys/class/leds/vibrator_single`, which the vibrator
  HAL needs), from Transsion's published source; for 5.10 it compiles into the code of the stock module. The node owners
  come from the stock vendor's `init.project.rc`.

## KMI

6.12 has no `module_layout` symbol. The gate (`kmi-gate.py` in the device tree, run by the
build and by `import-kernel.sh`) resolves every import of every module, including 6.12's
`__version_ext_*` long-name records, against the kernel and against the other modules'
exports, and checks every vermagic carries the imported kernel's release (`6.12.121-*`):

```
vendor_boot  188 modules · 10,028 imports · problems 0
vendor_dlkm  104 modules ·  7,316 imports · problems 0 (vendor_boot loaded)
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
