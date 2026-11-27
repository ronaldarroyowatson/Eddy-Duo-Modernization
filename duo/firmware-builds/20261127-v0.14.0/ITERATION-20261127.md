# Eddy Firmware Iteration - 2026-11-27

## Inputs

- Klipper source: upstream `v0.14.0`
- Klipper commit: `c9559fa04ec6`
- Local printer source at diagnosis: `v0.13.0-593-g2f05309d`
- Local printer source distance: 238 commits behind upstream `master`
- Target: BTT Eddy USB / Eddy Duo RP2040 MCU

## Build settings

```text
Micro-controller Architecture: RP2040
Bootloader offset: No bootloader
Flash chip: GENERIC_03H with CLKDIV 4
Communication interface: USB serial
USB vendor/product: 1d50:614e
```

## Build result

- Build succeeded.
- Output UF2 size: 92160 bytes.
- UF2 SHA256:
  `6f5a77bd89c500cd35063523db8715badecaf0d2793424f67486435f6e79c623`
- ELF SHA256:
  `0caf50b9fbcd4496477b59c2ec771d573d54227afc36bc53ce80dba80fe546f0`
- Config SHA256:
  `815968cad20ac5ea51e85f2b6729d1b9ea7c4a2a97173d9881088e58c6aef616`

## Pre-flash evidence

- No Eddy serial node: `/dev/serial/by-id/usb-Klipper_rp2040_50445061284BC91C-if00`
- No Eddy normal-mode USB identity.
- No Eddy BOOTSEL `2e8a:*` identity at the time of the build.
- Main STM32 and Nitehawk RP2040 serial IDs remain unchanged.
- Klipper remains in `error` with `mcu 'eddy': Unable to connect`.

## Flash decision

Do not flash until the exact Eddy BOOTSEL device appears. Firmware cannot be
loaded onto a board that is neither visible in normal USB mode nor in BOOTSEL.

## Flash steps

1. Disconnect Eddy USB.
2. Hold the Eddy BOOT/BOOTSEL button.
3. Connect USB directly to the Pi and hold BOOT for about 2 seconds.
4. Release BOOT.
5. Confirm `lsusb | grep -E '2e8a|1d50'`.
6. Flash only after the BOOTSEL ID is recorded.
7. Re-enumerate and verify `/dev/serial/by-id/*`.
8. Update `[mcu eddy] serial:` only to the new exact serial node.
9. Restart Klipper and preserve the previous config as a timestamped backup.

## Live BOOT-attempt check - 2026-11-27 16:17

At this check, Eddy was not represented by:

- `2e8a:*` BOOTSEL/UF2 mode;
- `1d50:614e` Klipper normal mode;
- `/dev/serial/by-id/usb-Klipper_rp2040_50445061284BC91C-if00`;
- any third `/dev/ttyACM*` or `/dev/ttyUSB*`.

Only the known Nitehawk RP2040 and main STM32 were enumerated.

This does not prove firmware is erased or corrupt. It proves that no Eddy USB
device was visible during the check. The decisive firmware test is a confirmed
BOOTSEL entry while the Eddy BOOT button is held and `lsusb` is run. If
BOOTSEL appears, the UF2 can be flashed. If BOOTSEL does not appear after a
confirmed direct-cable attempt, wiring/connector/controller remains the
highest-priority physical investigation.

## Confirmed no-BOOTSEL check - 2026-11-27 16:18

Linux was checked again and found no Eddy:

- no `2e8a:*`;
- no Eddy `1d50:614e`;
- no Eddy serial node;
- no third `ttyACM*` or `ttyUSB*`.

The only RP2040 USB device remains Nitehawk with serial
`3232323236199C3A`. The full USB inventory has no unknown Eddy-like device.

Therefore a firmware UF2 exists and is ready for use, but it cannot be loaded
until Eddy enters BOOTSEL or at least enumerates in a normal USB mode.
