# TA_Level
BLE level for astronomy use.  Offers local display and app connectivity.

## Features

- Level display — 19 red LEDs in a ring (12 outer, 6 inner, center) show tilt direction; the center LED indicates level.
- Inclinometer — pitch and roll against the calibrated level reference, calibrated per placement (pier, saddle, or flat surface).
- Compass — tilt-compensated magnetic heading from the accelerometer/magnetometer combo sensor, with on-mount calibration for nearby steel (legs, counterweights, motors). True North (magnetic declination from location/date) is planned.
- Vibration sensing and analysis — event-driven capture with history over BLE; NINA logging planned with the plugin.
- Resonance measurement — tap-to-wake ring-down capture, waveform over BLE, app-side FFT (smear and damping readouts).
- Two-board operation — two identical boards cooperate as sensor and remote display over direct BLE connectionless broadcast (no mesh); pairing by holding SW1, address stored in flash.
- USB-C charging and serial — rechargeable cell charged over USB-C; USB serial for data and programming without a separate TTL adapter.
- Rechargeable power — 40 mAh LIR2032 rechargeable coin cell in a holder, regulated 3.0 V rail. Estimated runtime ~20 days at 10 minutes of display use per day.
- Ruler form — 150 × 40 mm board, 1/2 in tripod-bolt hole, inch (1/8 in) and metric (1 mm) graduations, QR code to this site.

## Block diagram

![Block diagram](docs/block-diagram-revA.svg)

Rev A — Dec 10, 2026 decisions.

## Architecture

Revision A (Dec 2026). Each block lists its hardware and the software that depends on it.

### Power — battery, charger, regulator

- Hardware: LIR2032 40 mAh rechargeable coin cell in a BK-912 holder (hand-fitted after reflow, never reflowed;, hand-fitted after reflow, never reflowed) → LTC4071 shunt charger (4.2 V float, charge current set for the 40 mAh cell) → TPS7A02 LDO, 3.0 V regulated rail (Vcc). USB-C 5 V feeds the charger. Bulk decoupling kept at the rail. Cell protection approach under verification. No solar input in this revision.
- Software: no firmware control of charging (hardware-only). Optional battery-voltage ADC (P0.05) and VBUS sensing (P0.13) for charge-state reporting and serial-port gating.

### Controller — nRF52832 module (Raytac MDBT42Q-512KV2)

- Hardware: module with chip antenna; 32.768 kHz crystal (X2) for the low-frequency clock; DC/DC inductor fitted but LDO mode (DC/DC disabled); SWD test points for first flash; push-button SW1; RESET test point.
- Software: application firmware — level, inclinometer, vibration, and compass display modes; BLE (Nordic UART Service); sensor driver; charlieplex display driver; button handling (zero, pairing window). First flash via SWD/J-Link; USB serial uploads via the bridge (bootloader selection under evaluation).

### Sensor — LSM303AGR accelerometer + magnetometer (single combo part)

- Hardware: LGA-12 package, I2C (addresses 0x19 accel / 0x1E mag), one interrupt line (INT1); placed near the clamping zone for stiffness.
- Software: sensor driver; tilt compensation from the accelerometer; on-mount hard/soft-iron calibration stored per placement; both sensor blocks forced to power-down in sleep (required for the sleep budget). True North declination is planned.

### USB bridge — CP2102N

- Hardware: QFN-24, no crystal; powered from VBUS only (draws nothing from the cell when unplugged); UART TXD/RXD on P0.11/P0.12; DTR through 100 nF to RESET for auto-reset; VBUS divider to P0.13.
- Software: USB CDC serial; firmware opens the serial port only while VBUS is present (avoids leakage into the unpowered bridge); DTR auto-reset for uploads.

### Display — 19-LED charlieplex ring

- Hardware: 19 Kingbright KP-3216SURCK red LEDs (12 outer, 6 inner, center) on five charlieplex rails CP0–CP4, 150 Ω current-limiting resistors.
- Software: charlieplex scan driver; level-bubble, inclinometer, and vibration display modes. Display only — no torch mode through the ring (a separate torch LED is a later enhancement).

### USB-C connector

- Hardware: USB 2.0 receptacle, sink; 2 × 5.1 kΩ CC pull-downs; ESD protection on D+/D−/VBUS.
- Software: VBUS sensing (see bridge).

### Push-button — SW1

- Hardware: momentary push-button to GND on P0.25.
- Software: zero function; hold window for BLE pairing (address stored in flash); wake source.

## Hardware sources

Open source hardware. The KiCad 9 project for the Rev A board — schematic,
routed PCB, footprint library, and 3D models — is in
[`hardware/kicad/`](hardware/kicad/). Open `leveler_module.kicad_pro`.
The board carries the Open Source Hardware (OSHW) gear logo.

## Phased rollout

1. Android app (APK) — first. APKs are published under Releases.
2. iPhone app (App Store) — later.
3. NINA plugin — later.

## QR code

The QR code printed on the board points at https://taldridge.github.io/TA_Level/, the GitHub Pages site for this repository. Do not rename the repository or the GitHub account — printed QR codes cannot be updated.

## Status

Hardware revision in progress. No releases yet.

## Enhancements (considered, not implemented)

- Separate torch LED with its own switch, powered from the battery (VBATT) — later addition. The LED display ring is not used as a torch.
- Solar energy harvesting to charge the battery — architecture only, described here; not implemented in hardware.

## License

MIT — see LICENSE.
