# Eddy Duo in This Fork

This document explains what this fork adds on top of the original BIGTREETECH Eddy repository,
what remains upstream behavior, and the exact steps to run Eddy Duo reliably.

## Scope and Ownership

### Upstream (BIGTREETECH)

- Hardware design and baseline Eddy documentation
- Original sample configs and general calibration procedure
- Main README at repository root

### This fork (Eddy-Duo-Modernization)

- Dedicated Duo-focused scripts in duo/scripts:
  - setup-eddy-dev.sh
  - build-eddy-firmware.sh
  - flash-eddy-uf2.sh
- Reliable RP2040 build profile captured in duo/scripts/eddy-kconfig
- Remote BOOTSEL flash path (software request first, manual fallback)
- Duo sample configs:
  - duo/sample-eddy-duo.cfg
  - duo/sample-eddy-duo-homing.cfg
- This focused operations guide

## Hardware and Firmware Facts

| Feature | Eddy USB | Eddy Duo |
| --- | --- | --- |
| MCU | RP2040 | RP2040 |
| LDC1612 channels used | CH0 only | CH0 + CH1 |
| Coils | 1 | 2 |
| Temperature sensor | GPIO26 (NTC 3950) | GPIO26 (NTC 3950) |
| Required flash chip profile | GENERIC_03H CLKDIV 4 | GENERIC_03H CLKDIV 4 |
| Bootloader offset | No bootloader | No bootloader |

Required Klipper menuconfig values:

```text
Micro-controller Architecture:  Raspberry Pi RP2040
Bootloader offset:              No bootloader
Flash chip:                     GENERIC_03H with CLKDIV of 4
```

WARNING: Using the wrong flash-chip profile can compile successfully but produce intermittent
USB startup failures after reboot or power cycle.

## Quick Start for Eddy Duo

Run these steps on the Raspberry Pi host.

1. One-time environment setup:

```bash
bash ~/eddy-duo/scripts/setup-eddy-dev.sh
```

1. Build firmware with validated settings:

```bash
bash ~/eddy-duo/scripts/build-eddy-firmware.sh
```

1. Flash firmware (remote BOOTSEL path):

```bash
bash ~/eddy-duo/scripts/flash-eddy-uf2.sh
```

1. If the probe is hung and cannot accept software BOOTSEL:

```bash
bash ~/eddy-duo/scripts/flash-eddy-uf2.sh --manual
```

1. Apply one Duo sample config:

- Use duo/sample-eddy-duo.cfg for probe-only mode
- Use duo/sample-eddy-duo-homing.cfg for probe plus Z homing

1. Update machine-specific values in your printer config:

- mcu serial path
- x_offset and y_offset
- mesh_min and mesh_max
- home_xy_position (for homing variant)

1. Re-run the normal Eddy calibration sequence:

- LDC_CALIBRATE_DRIVE_CURRENT
- PROBE_EDDY_CURRENT_CALIBRATE_AUTO (or manual equivalent)
- BED_MESH_CALIBRATE
- TEMPERATURE_PROBE_CALIBRATE (USB workflows when needed)

## One-Line Restore After Pi Reinstall

If both repos are already present locally, run:

```powershell
powershell -ExecutionPolicy Bypass -File .\duo\scripts\restore-eddy-duo.ps1
```

If this is a clean PC/Pi recovery and you want repo sync + restore in one command, run:

```powershell
powershell -ExecutionPolicy Bypass -File .\duo\scripts\bootstrap-voron-rebuild.ps1
```

What it restores automatically:

1. copies all `duo/scripts` tools to `~/eddy-duo/scripts`
2. copies all `*.cfg` from your Voron config repo to `~/printer_data/config`
3. runs setup (`setup-eddy-dev.sh`)
4. reapplies USB hardening (`harden-eddy-usb.sh`)
5. reboots Pi and verifies Klipper is active

Optional flags:

- `-SkipSetup`
- `-SkipHardening`
- `-SkipReboot`
- `-VoronConfigRepoPath "C:\path\to\voron-config-repo"`

Bootstrap-only optional flags:

- `-WorkspaceRoot "C:\Users\<you>\Documents"`
- `-VoronRepoUrl "https://github.com/<owner>/voron-config-repo.git"`
- `-EddyRepoUrl "https://github.com/<owner>/Eddy-Duo-Modernization.git"`

## USB Stability Hardening (Recommended)

If you see intermittent "Lost communication with MCU" during homing, QGL, or probing,
apply host-side USB hardening on the Pi:

```bash
bash ~/eddy-duo/scripts/harden-eddy-usb.sh
```

This script does three things:

1. sets `usbcore.autosuspend=-1` in kernel cmdline
2. sets `usbcore.quirks=1d50:614e:k` to disable USB Link Power Management for Klipper USB MCUs
3. installs a udev rule (`/etc/udev/rules.d/99-klipper-usb-stability.rules`) to force:
  - `power/control=on` for Klipper USB MCUs (`1d50:614e`) and RP2040 BOOTSEL devices (`2e8a:*`)
  - `power/autosuspend=-1` and `power/autosuspend_delay_ms=-1` for `1d50:614e`
4. reloads and applies udev rules immediately

After running it, reboot once if prompted.

Important cable note:

- Keeping the cable mechanically fixed is good.
- Bundling Eddy USB in the same zip-tie path as stepper/heater/fan power wiring can still inject noise.
- Prefer physical separation from noisy motor/heater runs, plus a short shielded cable (ferrite helps).

## Incident Pattern: Lost Communication With MCU 'eddy'

Observed failure signature from field debugging:

1. Klipper shutdown shows `Lost communication with MCU 'eddy'`
2. Kernel logs show standalone Eddy USB disconnect/re-enumeration (for example `usb 3-1`)
3. `vcgencmd get_throttled` reports `0x0` (no Pi undervoltage)

This pattern usually indicates link integrity issues on the Eddy USB path (connector strain, cable quality, routing noise), not config syntax or host CPU/power collapse.

Immediate recovery command:

```bash
curl -s -X POST "http://127.0.0.1:7125/printer/gcode/script?script=FIRMWARE_RESTART"
```

Then verify:

```bash
curl -s http://127.0.0.1:7125/printer/info
```

## If Disconnects Continue: Collect Diagnostics

After a failure (for example during homing or QGL), run:

```bash
bash ~/eddy-duo/scripts/collect-eddy-diagnostics.sh
```

This creates a timestamped bundle in:

```text
~/eddy-duo/diagnostics/eddy-diagnostics-YYYYMMDD_HHMMSS/
```

It captures:

- Klipper error excerpts from current and previous logs
- recent kernel USB events
- klipper service logs
- serial/tty device state, `lsusb`, and USB tree
- kernel cmdline and active udev power rule

## What Changed Versus Original Flash Flow

Original root README flow uses manual BOOTSEL press and make flash.

This fork adds a safer operator flow:

1. request bootloader over live USB serial
2. flash with picotool
3. verify Eddy re-enumeration
4. restart Klipper

Manual BOOTSEL is still supported via --manual for recovery scenarios.

## Current Limitations and Important Notes

1. Upstream Klipper currently treats loss of any configured MCU as a shutdown event.
   If Eddy disconnects mid-print, the print can stop.

2. True dual-channel behavior in mainline may still require deeper LDC1612 path changes,
   depending on your intended averaging/synchronization model.

3. Keep Klipper itself on mainline in ~/klipper. This fork does not vendor Klipper source.

## Updating After Future Klipper Releases

Typical upgrade cycle:

```bash
cd ~/klipper
git pull
bash ~/eddy-duo/scripts/build-eddy-firmware.sh
bash ~/eddy-duo/scripts/flash-eddy-uf2.sh
```

If Klipper changes config symbols or Eddy probe config syntax, build-time verification and
runtime config errors should surface quickly.

## Verified 2026-11-27 v0.14.0 Build

A clean Eddy RP2040 build was compiled from the upstream Klipper `v0.14.0` tag
(`c9559fa04ec6`, release 2026-11-20) with:

- RP2040 architecture
- USB serial communication
- no bootloader offset
- `GENERIC_03H` flash chip
- stage2 CLKDIV 4

Artifact:

- `duo/firmware-builds/20261127-v0.14.0/eddy-rp2040-v0.14.0-20261127_161535.uf2`
- SHA256:
  `6f5a77bd89c500cd35063523db8715badecaf0d2793424f67486435f6e79c623`

This artifact passed local build/critical-setting verification but has not been
flashed. Flashing remains blocked until Eddy appears as a RP2040 BOOTSEL USB
device (`2e8a:*`) or a working normal serial device returns. The build must not
be used as a substitute for verifying the USB cable, connector, data wires,
board, or BOOTSEL mode.

## Key Files in This Fork

- duo/scripts/setup-eddy-dev.sh
- duo/scripts/build-eddy-firmware.sh
- duo/scripts/flash-eddy-uf2.sh
- duo/scripts/harden-eddy-usb.sh
- duo/scripts/collect-eddy-diagnostics.sh
- duo/scripts/eddy-kconfig
- duo/sample-eddy-duo.cfg
- duo/sample-eddy-duo-homing.cfg
