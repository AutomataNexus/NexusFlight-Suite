# Changelog

All notable changes to NexusFlight Suite will be documented in this file.

## Development builds, 2026-11-22 to 2026-12-05 (pre-beta)

NexusFlight is pre-beta. NexusGround is open to download; NexusFlight and CoreDrive firmware go to beta testers on request. Each item says how far it was tested. Items already listed in the 2026-11-26 release below are not repeated.

### 2026-12-05
- **Boards flown: four.** The BETAFPV Air65 II Championship Edition (full stack: NexusFlight with CoreDrive-8051 on all four ESCs), a Matek F411, a T-Motor F411 and a T-Motor F7.
- Firmware downloads moved to beta access on request; NexusGround stays a public download.

### NexusFlight firmware
**Control stack** (each part on its own switch mode: Kalman filter 62, ADRC 63, Nexus stack 64, NexusTune 65; read while disarmed and kept for the flight)
- **ADRC on the measured plant:** motor lag and loop delay inside the observer, a reference model in place of the stick feedforward, plant gain scaled with the loaded cell voltage, a lower gain at chopped throttle once airborne, and a model of the rotors' yaw reaction. Flown on the Air65 II.
- **Kalman gyro filter, model mode:** the prediction carries the motor command through the measured lag and a disturbance state learned from the innovation. Two further adaptation modes besides the original. Flown.
- **Attitude estimate:** learns the gyro bias; accelerometer gate taken from a 5 Hz average so blade-pass vibration no longer rejects it; counts the time of gyro samples the loop lost.
- **System identification:** a small PRBS excitation on the roll and pitch setpoints, only in a real hover (gated on throttle, sticks and airborne time), logged for the tuner.

**Tuning**
- **Osprey v1**, the first trained NexusTune model for the Nexus stack (8,608 bytes, on the flight controller). It recommends; suggestions are reviewed and applied on the ground in NexusGround. Flying in recommend mode.
- Vireo remains the PID tuner, unchanged. Learned gains are applied only when accepted in NexusGround, and the OSD shows `TUNE OK` until they are saved.

**Filtering**
- **RPM filter:** motor harmonics above the loop's Nyquist frequency folded back to where they alias (`rpm_filter_fold`); adaptive notch depth and width, per-motor weights and predicted motor frequency (all off by default). The 12 notches share one coefficient set across the three axes: less CPU, flight bit-identical.
- **Diagonal cut:** a peaking cut for a frame wobble band (`diag_cut_hz`, `_q`, `_db`, `_axis`), flown at 48 Hz.
- Gyro loop timed from the BMI270's data-ready line (`gyro_data_ready`), the gyro's own lowpass selectable (`gyro_hardware_lpf`), first D-term lowpass optionally second-order Butterworth.

**Motors and ESCs**
- **Virtual KV:** fly higher-KV motors like lower-KV ones on an AUX switch, with an OSD readout (`KV 75%`).
- **Extended DShot telemetry (EDT)** requested from the ESCs while disarmed, never delaying arming. CoreDrive's cumulative ESC counters (demag power cuts, zero-cross timeouts, late commutations, desyncs, start stalls, temperature, settings checksum) are decoded and logged.
- DShot telemetry decoder fits each ESC's bit clock and rescues frames only when they agree with the motor's speed.
- Motor test covers the full range like Betaflight (disarmed only, 5 s timeout), cancelled when ESC passthrough starts.

**Blackbox**
- Logging at 1.6 kHz, on by default. Log formats 1 to 3 (extension records, AUX switch positions, per-motor ESC columns) and log version 10 with 24-field ESC records.
- Burst logging from the CLI or a switch; quick erase of only the blocks a log uses, checked blank afterwards; a failed page program drops queued frames instead of writing past the gap.

**Boards**
- GEPRC 2-6S F411 AIO (Betaflight MATEKF411 target), with an MPU-6000 driver. Flown.
- T-Motor F411 1S AIO with its on-board SX1280 ExpressLRS receiver, speaking ExpressLRS 3.x. Flown.

**Safety and robustness**
- No runtime limit can reset the flight controller; panic paths are out of the flight loop; stack margin measured and kept.
- The loop rate is measured; an overrun blocks arming and sheds the tuner for the flight.
- Gyro calibration detects a turn-and-stop and a stuck or silent sensor.
- VTX: SmartAudio brought to the configured channel and power at start-up, never powered up in the pits before the pit switch is seen, never retuned while armed.

**Betaflight behaviour**
- HORIZON matches Betaflight exactly; I-term held at zero on the ground at zero throttle before air mode, as Betaflight.
- The whole tuning configuration is settable, readable, dumped and diffed from the CLI.

### CoreDrive-8051 (EFM8BB51 ESCs)
- **Rewritten in Rust**, compiled to the 8051 by our own Rust-to-8051 toolchain: the run loop, interrupt handlers, start-up, commutation steps, hardware init, beeps, flash and scheduler. Hot paths measured against the assembler and kept in whichever is faster. Every image is checked in the ESC simulator before release.
- A telemetry reply for every DShot frame, with a bounded resend and shorter interrupts-off stretches.
- **ESC counters** in the extended DShot telemetry, cumulative from power-up: demag power cuts, zero-cross timeouts, late commutations, desyncs, start stalls, settings checksum.
- **Per-ESC tuning without a reflash:** demag cut, demag advance, demag threshold and timing stored in each ESC's settings page and changed through the flight controller.
- Staged start-up tones in step with ESC init; a power-up wait for the first DShot frame.
- All five Bluejay BB51 layouts (A to E) built and compared byte for byte at release.

### NexusGround (development builds)
- **ESC page:** Bluejay and CoreDrive settings, backup, and HEX flashing over the flight controller's 4-way passthrough, in a bootloader-safe order with readback; recovery of a half-written ESC; per-ESC settings read and written without reflashing.
- **Blackbox explorer:** flight playback; Osprey breakdown with apply and revert of its suggestions; an ESCs tab with a pack summary, a grade per ESC, events in context, throttle bands, thermal rise and hover ripple; motor-lag and filter identification from burst logs.
- Control Stack page with the advanced settings, an Advanced (CLI) panel, selectable modes 61 to 65, a Virtual KV card and its OSD element.
- Gyro temperature in the status strip, a whoop model in the 3D view, new emblem and app icons; one page's error can no longer blank the app.

### Tools
- **NexusFlight Log Viewer:** opens a log or a flash dump, plots every arm, step response, and an airframe health section (prop and frame vibration from steady flight).
- ESC benchmark report from a log: telemetry quality, motor response, speed, eRPM smoothness and the CoreDrive counters per ESC.
- A written ESC tuning procedure: one setting on one ESC per pack, judged against the other ESCs in the same pack.

## [NexusGround 0.5.0 / NexusFlight 0.4.0 / CoreDrive-8051 0.4.0] - 2026-11-26

Three releases, published together on 2026-11-26. They are the builds running on our BETAFPV Air65 II Championship Edition. Each release carries a `SHA256SUMS` file.

| Release | Build | File | SHA-256 |
|---------|-------|------|---------|
| [NexusGround 0.5.0](https://github.com/AutomataNexus/NexusFlight-Suite/releases/tag/nexusground-v0.5.0) | 32d4ff4 | `NexusGround_0.5.0_x64_portable.exe` (Windows 10/11, portable, needs WebView2) | `58dedb2b91c1ca63620f869407022e1ed2b6234c755bf51c2eacf78207d91443` |
| NexusFlight firmware 0.4.0 (beta testers, on request) | 918f0d0 | `nexusflight-betafpv_g473_v2.bin` (Air65 II, Matrix 1S 5IN1 II only) | `4e526841cea8a491d82d6374b7c972e52c5787d21b629495bb0cd5eb75e9547c` |
| CoreDrive-8051 0.4.0 (beta testers, on request) | c333237 | `coredrive-8051_A_X_05_96_v0.4.0.hex` (EFM8BB51, layout A_X_05) | `5a4b93fedc6dc5daf3cb5ae443403b356b3959f6a60b63c0e3a9986bc9475e05` |

- **NexusGround 0.5.0** is the redesign, released for the first time. Windows only; Linux and macOS builds of 0.5.0 are not published yet. Its internal version string still says 0.4.3.
- **NexusFlight 0.4.0** is for the BETAFPV Matrix 1S 5IN1 II (`betafpv_g473_v2`) only. It reports NXFC 0.3.3 over MSP; 0.4.0 is build 918f0d0. Flash it over the ROM DFU bootloader at 0x08000000 with the battery out. Other boards were not built or flown at this commit, so no images for them are in this release.
- **CoreDrive-8051 0.4.0** is for the Air65 II's EFM8BB51 ESCs (layout A_X_05), flashed from NexusGround's ESC page through the flight controller.

The entries below are the work that went into these builds, kept as written at the time. Each item says how far it was tested.

### 2026-11-26
- **Fallback gain designer removed from the flight controller** (the source of the old 845 ms stall); Vireo inference overrun bounded. Flashed, bench-checked; flight next.
- **Vireo on AUX5**, sharing the control-stack switch (high when arming = PID stack and tuning). **OSD tune indicator**: a vireo + `TUNE` / `TUNE OK` / `TUNE ABORT`. Learned gains are pending until accepted or discarded in NexusGround.
- **New OSD boot logo**: the NexusFlight wordmark with the vireo.
- Config changes, saves and accelerometer calibration are never applied while armed; saves are confirmed only after the flash write; reset restores the board's defaults.
- Rate changes from NexusGround now save (the FC was refusing them); saved values read back unchanged.
- NexusGround (development build): every page checked end to end against the FC; safer ESC flashing and restore; motor stop always last; quick blackbox erase; new vireo app icon.

### 2026-11-25
- **Full stack flying:** CoreDrive-8051 flashed to all four Air65 II ESCs (backed up, written in a bootloader-safe order, read back) and flown with NexusFlight. Pilot: "buttery, punchy, smooth", untuned.
- Bidirectional DShot telemetry on CoreDrive: at or below 0.4 % errors per motor on the bench, against 4-27 % for stock Bluejay on the same quad; same top speed.


### NexusFlight Firmware (development builds)

**Air65 II Championship Edition: all features operational (later on 2026-11-23)**
- Our pilot reports every feature of the Air65 II build working in flight: flight modes, turtle, beeper, pit mode, RPM filter on bidirectional DShot, CRSF telemetry, current sensor, OSD and stats screen, blackbox.
- **In-flight freeze fixed.** Blackbox logs with per-task timing and cycle-counter timestamps showed the flight loop stalling for about 845 ms (three times in 13 flights, and in each crash), long enough for the ESCs to drop out. The cause was NexusTune's onboard gain designer running inside the flight loop while armed, whatever the tune switch said. It now runs only when tuning is on with no Vireo model loaded. Desyncs and freezes are gone.
- **OSD live** on software SPI (the fault was in our hardware SPI setup, not the chip), with the **NexusFlight boot logo** written to the OSD chip's font memory while disarmed. OSD background boxes off by default.
- **Vireo flight-tested and operational.** Flight data will be published in the README.
- Receiver UART on a DMA ring, so CRSF frames are no longer cut short.
- Blackbox frames carry link quality, RF mode, DShot and receiver error counts, eRPM and task timing; decoder fixed to accept them.
- Configurator command to set the NexusTune switch channel (refused while armed).
- The earlier "first flight" notes below are kept for the record; the open issues they list are fixed.

**BETAFPV Air65 II (`betafpv_g473_v2`, Matrix 1S 5IN1 II): first flight**
- Flashed to two Air65 II quads over USB with no BOOT button, every flash read back and checked.
- **First flight on 2026-11-23**, props on, on stock Bluejay ESCs. It flew well through normal flying. During hard flips and a punch into a 180° turn it lost a motor or its receiver link and crashed. **Cause unknown**; that flight was not logged (see Blackbox below).
- Verified on hardware: USB and MSP v2, BMI270 detection at 3.2 kHz, attitude, ELRS receiver, DShot motor output and arming, SmartAudio readout of the VTX, the 16 MB blackbox flash chip, and MSP reboot to the DFU bootloader (about 1.2 s, no button).
- Board defaults ported from our pilot's own Betaflight tune: Betaflight motor order and axis signs, -135° board alignment, props out, Actual rates, throttle curve, PIDs, AUX mode ranges and arming on any AUX range.
- Flight features ported from Betaflight (built and simulator-tested; not yet confirmed on hardware): angle and horizon, turtle, beeper and DShot beacons, VTX pit-mode switch, RPM filter, SDFT dynamic notch, TPA, anti-gravity, D-max, dynamic D lowpass, I-term relax, airmode, dynamic idle, feedforward jitter reduction, CRSF telemetry to the radio, current sensor, Betaflight-font OSD elements and the post-flight stats screen, motor test from the configurator (disarmed, 10% cap, 5 s timeout).
- **Known open issues:** no OSD in the goggles yet (fix in progress, untested on hardware); the unexplained in-flight drop above; Betaflight Configurator (MSP v1) does not connect.

**Vireo in-flight tuner (NexusTune)**
- Vireo v8, trained with Oxiryn, compiled into the Air65 II build. Acts only with AUX5 high and its confidence at or above 0.5; the supervisor reverts to the pilot's tune on risk and keeps the last good gains.
- Every tuning step, and every tenth set of model inputs, is written to the blackbox with a CRC.
- In SITL, v8 improved the tune in 15 of 24 flights and stayed safe in all of them. P/D accuracy is 0.122 octaves against a 0.12 gate, so training continues. **Not yet evaluated in flight.**

**Blackbox**
- Logs to the board's SPI flash chip (16 MB on the Air65 II, size read from the JEDEC ID) at 1 kHz by DMA, appending after existing logs and never erasing automatically.
- Logging stops after a failsafe landing, so a board left on USB power no longer fills the chip. (The first flight's log was lost this way.)
- Fast streaming download (`MSP_DATAFLASH_DUMP`): 1 MB pieces with a CRC-32 each, replacing a page-by-page read that took about 17 minutes for a full chip. The command answers on hardware; full-chip speed not yet measured.
- Verified on hardware: chip detection, full erase, empty-chip readback. A full in-flight log has not yet been downloaded and decoded.

**STM32G473 target fixes** (affect every G473 board)
- DShot DMA request, DMA burst register address (the G4's TIMx_DMAR is not at the F4's offset), ADC clock, 170 MHz boost mode and flash erase pages were each wrong in a way that stops a real board. All fixed. The first Air65 II battery test armed with no motor turning because of the burst register.
- The OSD keeps looking for the AT7456E after start-up, since on the Air65 II it only powers up with the battery.

**Flashing safety**
- Reboot-to-bootloader now remaps system flash before jumping to the ROM bootloader (G4 and F4). An earlier build hung at this step on the Air65 II.
- Boot simulator extended: SPI flash with DMA and page programming, G4 DMA burst registers, the bootloader-jump remap, and a "battery plugged in after USB" scenario. It now fails the older broken images and passes the current ones.

### NexusGround (development build)

- **Redesign** in teal, graphite and cream, with light and dark themes, grouped navigation and a live status strip (craft, arm state, modes, battery, link, loop time, CPU, Vireo).
- **Runs on Windows** as a native development build.
- NexusTune tab with Vireo's live model, state and confidence; blackbox explorer that uses the fast download, decodes the chip log format and shows Vireo's tuning record; OSD layout read from and saved to the FC with a teal/grey/cream preview; Actual-rates preview; motor test; profiles that save without a database server.
- Fixed an idle request storm to the FC caused by unstable hook objects.

### Coming next

- First Vireo tuning flight on this build, then a tune from blackbox logs.
- NexusGround 0.5.0 for Linux and macOS.
- NexusFlight images for the other supported boards once each has been built and flown at the current commit.

## [NexusGround 0.4.1 to 0.4.3 / NexusFlight 0.3.3] - 2026-02-19

- **NexusFlight 0.3.3:** F411 system clock fixed; DFU flashing fixed; images for all 29 board definitions.
- **NexusGround 0.4.1 to 0.4.3:** Windows and Linux builds; the firmware flasher brought into the app.

## Between releases, 2026-03 to 2026-10

No public release in this stretch. The work that led to the Air65 II builds:
- **Simulation before hardware:** a software-in-the-loop quad (SITL) and a boot simulator that runs each firmware image's start-up, bootloader jump and flash access on a modelled MCU. Every image since has to pass it.
- **NexusTune:** the Vireo in-flight tuner trained in SITL against the flight core, with a supervisor that reverts to the pilot's tune on risk.
- **CoreDrive on 8-bit ESCs:** study of the Bluejay ESC interface and the EFM8 parts, and the start of our own Rust-to-8051 toolchain.
- **Test boards:** stock Betaflight and Bluejay backups and logs taken from the boards we fly, as the reference for porting.
- **NexusGround redesign** begun: new layout, light and dark themes, grouped navigation.
- Flight core host test suite grown toward the 1500+ tests it has today.

## [0.2.0 / 0.3.2] — 2026-02-18

### NexusFlight Firmware v0.3.2

**Major feature release — novel flight control algorithms and expanded MCU support.**

**New MCU Targets:**
- STM32G4 (STM32G473/G431) — 170 MHz Cortex-M4F, DMAMUX, page-based flash
- STM32H7 (STM32H743/H723) — 480 MHz Cortex-M7F, AXI SRAM DMA, D-cache management
- All four STM32 families now share identical flight pipeline and feature set

**Novel Control Algorithms (none of these exist in Betaflight):**
- **Adaptive Kalman gyro filter** — Per-axis 1D Kalman with adaptive measurement noise. Adjusts trust between prediction and measurement based on actual noise levels. Replaces PT1+biquad lowpass chain when enabled. ~50% less phase lag at equivalent noise rejection.
- **ADRC rate controller** — Active Disturbance Rejection Control with Extended State Observer. Estimates and cancels total disturbance (wind, prop wash, weight changes, motor nonlinearity) in real-time. Single bandwidth parameter vs. four PID gains. Roll/pitch ADRC + PID yaw hybrid mode supported.
- **Cross-axis decoupling feedforward** — Pre-compensates gyroscopic precession torques during yaw maneuvers. Yaw acceleration produces roll/pitch corrections.
- **Model-based gain scheduling** — Scales all PID terms using thrust model curves (linear/sqrt/model-based) and battery voltage compensation. Handles the full flight envelope instead of simple TPA.

**Navigation:**
- **9-state Extended Kalman Filter** — GPS-IMU fusion for position (NED), velocity (NED), wind (NE), vertical acceleration bias
- **Position Hold** — Cascaded PID controller (position → velocity → lean angle) with heading rotation
- **Waypoint Mission** — Autonomous multi-point navigation state machine (Idle → InTransit → Holding → RTH → Landing → Complete)
- **GPS Rescue rewrite** — Wind-aware and battery-aware return-to-home via EKF or raw GPS fallback
- **Two new flight modes**: PosHold, WaypointMission (total: 7 modes)

**Blackbox v3:**
- Expanded frame from 36 to 96 bytes
- Dual gyro recording (raw + filtered)
- Separated PID terms (P/I/D/FF per axis)
- Setpoint, sensor data (vbat, current, RSSI, CPU, loop time)
- 4 debug channels (auto-populated: Kalman gain, innovation, ESO disturbance, ESO error)

**Debug Telemetry:**
- New MSP commands: MSP_RAW_IMU (102), MSP_ATTITUDE (108), MSP_DEBUG (254), MSP_SENSOR_STATUS (0x1F20), MSP_DEBUG_STREAM (0x1F21)
- `FcStatus` shared between main loop and USB task via `Mutex<RefCell<FcStatus>>`
- Live CPU load, loop time, battery voltage, RSSI in telemetry stream

**Other:**
- PID controller returns separated `PidTerms { p, i, d, ff, total }` and `PidBankOutput`
- `RateController` enum: PID, ADRC, or hybrid (ADRC roll/pitch + PID yaw)
- CONFIG_VERSION bumped to 4 (auto-migration from v2/v3)
- HDZero VTX support wired in G4/H7 targets
- Flash region definitions for all 6 MCU variants
- 458 nexus-core tests (up from 354)
- 84 nexus-drivers tests (up from 81)

### NexusGround v0.3.2

**Major configurator update — auto-tune, debug telemetry, toast notifications.**

**New Tabs:**
- **Auto-Tune** — Frequency-domain system identification from blackbox logs. Welch's method (512-point FFT, 50% overlap, Hann window) estimates closed-loop transfer function. Extracts plant model, designs optimal PID gains for target bandwidth/phase margin. Bode plot + step response visualization.
- **Debug** — Live 20Hz debug telemetry stream. Four SVG mini-charts (gyro, PID output, motors, loop time/CPU). Status bar with battery/RSSI/debug channels. Scrolling log console with timestamped entries. Export to .log file.
- **Firmware Flasher** — AN3155 UART bootloader protocol with chip auto-detection, step-based workflow (select → backup → bootloader → flash), automatic config backup

**Toast Notification System:**
- Global `ToastProvider` with `useToast()` hook
- All 8 interactive tabs wired: PID, Rates, Motors, Gyro, Setup, ESC, AutoTune, FirmwareFlasher
- Success/error/warning levels with auto-dismiss

**Other:**
- 15 total tabs (up from 14)
- Version bump to 0.3.2 (from 0.3.1)
- New TypeScript types: DebugStream, RawImu, Attitude
- New hook methods: getDebugStream, getRawImu, getAttitude
- `rustfft` dependency added for auto-tune FFT

### NexusCore v0.3.2

- 4 new modules: kalman, adrc, cross_coupling, gain_schedule
- Navigation module: ekf, geo, pos_hold, waypoint
- PidTerms struct for separated PID component access
- RateController enum for PID/ADRC/hybrid switching
- Blackbox v3 frame (96 bytes) with expanded telemetry
- CONFIG_VERSION 4 with auto-migration
- 458 unit tests (up from 354)

---

## [0.1.0] — 2026-02-16

### NexusFlight Firmware v0.1.0

**Initial release.**

- PID controller with feed-forward, I-term relax, anti-gravity, and TPA
- AHRS sensor fusion (complementary filter)
- Filter chain: PT1, PT2, Biquad, Notch, Dynamic Notch (FFT and RPM-based)
- MSP v2 protocol for configuration
- CRSF / ELRS receiver support with bidirectional telemetry
- S.BUS receiver support
- DShot 150/300/600 motor output with bidirectional telemetry (eRPM via GCR)
- BMI270, ICM-42688-P, MPU6000, ICM-20689 gyro/accel drivers
- MAX7456 OSD with configurable element layout
- SmartAudio v1/v2 and Tramp IRC VTX control
- u-blox GPS (UBX binary protocol) with GPS Rescue
- Blackbox logging to onboard dataflash with delta compression
- Arming checks, failsafe, launch control, turtle mode
- Battery voltage/current monitoring
- LED strip control (WS2812)
- CLI for advanced configuration
- 27 supported boards across STM32F4/F7/H7 and AT32F435

### CoreDrive ESC Firmware v0.1.0

**Initial release — Field-Oriented Control for BLDC motor ESCs.**

- **Dual control modes:** Six-Step (trapezoidal) and FOC (sinusoidal) — switchable per ESC
- **FOC engine:** D-Q axis decomposition with independent PI controllers
  - D-axis (direct/flux) Kp/Ki tuning
  - Q-axis (quadrature/torque) Kp/Ki tuning
  - Motor resistance and inductance compensation
  - Back-EMF sensorless observer for rotor position estimation
- **Startup sequence:** Configurable listen, align, ramp pipeline with recovery and anti-stall
- **Protection systems:** Over-current, over-temperature, under-voltage, desync detection, stall timeout
- **Motor configuration:** Direction, timing advance (0-30 deg), PWM frequency (24/48/96 kHz), pole pairs
- **3D mode:** Bidirectional motor control for acrobatic flight
- **Extended DShot Telemetry (EDT):** Real-time eRPM, temperature, current, voltage per ESC
- **4-way passthrough:** Configure individual ESCs through the flight controller via MSP

### NexusGround v0.1.0

**Initial release.**

- 14 configuration tabs: Setup, Firmware, PID Tuning, Rates, Receiver, Motors, Gyro/Filters, OSD, VTX, GPS, Blackbox, CLI, ESC/CoreDrive
- **ESC/CoreDrive tab:** Per-motor detection, FOC tuning panel (D/Q-axis PID, motor model parameters, observer gain), protection thresholds, startup sequence config
- Built-in firmware flasher with AN3155 bootloader protocol
- Build-from-source workflow (compiles firmware for your board)
- Pre-built .bin flashing via file browser
- Automatic config backup to Aegis-DB before flashing
- Real-time MSP communication over serial
- 27-board database with auto-detection
- Dark and light theme with persistence
- Profile management (save/load/switch configurations)
- Windows (NSIS installer) and Linux (.deb, .rpm, .AppImage) packages

### NexusCore v0.1.0

**Initial release.**

- `no_std` compatible core flight algorithms library
- PID controller, AHRS, filter chains, RC command processing
- MSP v2 codec and command handler (including 4-way ESC passthrough protocol)
- DShot frame encoding/decoding with bidirectional GCR telemetry
- Dynamic notch filters driven by motor RPM telemetry
- GPS UBX parser and GPS Rescue
- OSD layout engine and DisplayPort protocol
- VTX SmartAudio and Tramp protocol implementations
- Blackbox frame encoding with delta compression
- Failsafe state machine
- Flight mode management
- 354 unit tests with benchmarks
