# Pekkla Custom Betaflight Features

This document describes the behavior that differs from upstream Betaflight in the validated Pekkla `2025.12.2` firmware build.

These changes are firmware-wide source changes. They are not limited to one target, although the intended build target for the current work is `GEPRCF405` (`STM32F405`).

## Documented snapshot

| Item | Value |
| --- | --- |
| Repository | `Hofmana-labs/betaflight-pekkla` |
| Validation branch | `codex/geprcf405-vtx-servo-osd-2025.12.2` |
| Firmware version | `2025.12.2` |
| Official base commit | `79065c96b` (`2025.12.2` tag) |
| Custom VTX branch head | `fbfa63c21b` |
| Config submodule revision | `e378347` |
| Intended target | `GEPRCF405` |
| MCU | `STM32F405` |
| Documentation date | 2026-07-15 |

The Servo 1 OSD feature was an uncommitted working-tree change on top of `fbfa63c21b` when this build was validated. Linux aarch64 SDK support is already committed as `28c2c3d93` on this branch. Update this section with the Servo OSD commit hash after committing it.

## Custom behavior summary

The current branch intentionally provides:

- VTX band, channel, and direct-frequency updates while armed.
- VTX control and AUX activation-condition band/channel updates while armed.
- Firmware-side VTX frequency acceptance from `1` through `7000` MHz.
- A configurable `SERVO1 STATE` OSD element driven by the commanded PWM for physical servo output slot 1.
- Pinned Arm GNU 13.3.Rel1 SDK installation support on Linux aarch64 build hosts.

The custom changes do not modify arming rules, failsafe behavior, receiver processing, motor output, PID control, mixer calculations, gyro processing, or the electrical VTX/servo capabilities of connected hardware.

## VTX behavior

### Band, channel, and frequency changes while armed

Commit:

```text
5372c2968 Allow VTX band and frequency changes while armed
```

Changed file:

```text
src/main/io/vtx.c
```

Upstream guarded band/channel and direct-frequency processing with `!ARMING_FLAG(ARMED)`. This commit removes those two guards. When the configured VTX value differs from the value reported by the VTX device, Betaflight may now submit the update while the craft is armed.

The existing VTX scheduler behavior remains in place: while armed, `vtxCommonProcess()` runs when an update is pending. Existing low-power-disarm calculations, failsafe checks, and VTX device/protocol handling remain unchanged.

### VTX control and AUX channel changes while armed

Commit:

```text
9f0eb1a8a Allow VTX control channel changes while armed
```

Changed file:

```text
src/main/io/vtx_control.c
```

Upstream permanently locked VTX control band/channel changes after observing the armed state. This commit removes that lock. The following inputs can therefore change the configured VTX band/channel while armed:

- Increment/decrement band controls.
- Increment/decrement channel controls.
- VTX channel activation conditions driven by AUX ranges.

Power selection in activation conditions remains supported by the surrounding upstream code; this patch specifically changes the band/channel lock behavior.

### Expanded accepted frequency range

Commit:

```text
fbfa63c21 Expand VTX frequency limits to 1-7000 MHz
```

Changed constants:

| File | Constants | Range |
| --- | --- | --- |
| `src/main/drivers/vtx_common.h` | `VTX_SETTINGS_MIN_FREQUENCY_MHZ`, `VTX_SETTINGS_MAX_FREQUENCY_MHZ` | `1-7000` MHz |
| `src/main/drivers/vtx_table.h` | `VTX_TABLE_MIN_USER_FREQ`, `VTX_TABLE_MAX_USER_FREQ` | `1-7000` MHz |
| `src/main/io/vtx_smartaudio.h` | `VTX_SMARTAUDIO_MIN_FREQUENCY_MHZ`, `VTX_SMARTAUDIO_MAX_FREQUENCY_MHZ` | `1-7000` MHz |
| `src/main/io/vtx_tramp.h` | `VTX_TRAMP_MIN_FREQUENCY_MHZ`, `VTX_TRAMP_MAX_FREQUENCY_MHZ` | `1-7000` MHz |

This only widens firmware validation. It does not make a VTX transmit outside its hardware or protocol range, guarantee that a command is accepted, or make a frequency legal to use. The operator remains responsible for hardware limits, antennas, licensing, and local radio regulations.

### VTX behavior intentionally left unchanged

- Pit-mode switching in `vtxProcessPitMode()` remains guarded by `!ARMING_FLAG(ARMED)`.
- Low-power-disarm behavior remains active.
- VTX device availability and protocol acknowledgements are still required.
- These patches do not add new VTX power levels.
- CLI mode still suspends normal VTX updates.

### VTX risk and bench test

Changing frequency or band while armed can immediately interrupt the video link. An invalid or unsupported value can leave the aircraft without usable video.

Bench-test with props removed:

1. Save `diff all` before flashing.
2. Confirm the configured VTX table and the connected VTX protocol.
3. Verify normal band/channel and direct-frequency updates while disarmed.
4. Arm without props and verify a controlled band/channel change.
5. Exercise every configured VTX AUX activation range.
6. Confirm the VTX-reported band, channel, frequency, and power after every transition.
7. Confirm pit-mode and low-power-disarm behavior are unchanged.
8. Repeat the test with the intended goggles or receiver and antennas attached.

Do not perform the first validation in flight.

## Servo 1 state OSD element

### Purpose

`SERVO1 STATE` is one OSD element that displays one of three configurable strings according to the commanded PWM for physical servo output slot 1.

The value is observed after servo mixing and filtering, at the point where the flight layer submits the value to `servoWrite(0, value)`. This avoids assuming that logical `servo[0]` is physical Servo 1; mixer modes map logical servo channels to physical outputs differently.

This is commanded-value observation, not electrical feedback. The firmware does not measure the pulse on the output pin. The `GEPRCF405` target does not define a default `SERVO1_PIN`, so the required servo resource must be configured for the hardware. If the flight layer submits output slot 1 while no usable pin is mapped, the OSD can still show the submitted value.

### State calculation

Default configuration:

| State | Initial PWM range | Default text |
| --- | --- | --- |
| Low | Below `1300` microseconds | `LOW` |
| Middle | `1300-1700` microseconds | `MID` |
| High | Above `1700` microseconds | `HIGH` |

The configured hysteresis defaults to `25` microseconds. It prevents rapid text switching when PWM noise is near a boundary:

- From low, the value must reach `low threshold + hysteresis` before entering middle.
- From middle, the value must fall below `low threshold - hysteresis` to enter low.
- From middle, the value must rise above `high threshold + hysteresis` to enter high.
- From high, the value must reach `high threshold - hysteresis` before returning to middle.
- A large jump may move directly between low and high.

If the two PWM thresholds are configured in reverse order, the renderer normalizes them with `MIN()` and `MAX()`. Hysteresis is limited at runtime to no more than half the distance between the effective thresholds.

The element is hidden until physical output slot 1 is submitted during the current servo-write cycle. The three strings are padded to the longest configured string so switching from a longer string to a shorter one clears stale OSD characters. If all three strings are empty, the element is hidden.

### CLI settings

| Setting | Default | Allowed value |
| --- | --- | --- |
| `osd_servo1_text_low` | `LOW` | `1-16` characters, or `-` to clear |
| `osd_servo1_text_mid` | `MID` | `1-16` characters, or `-` to clear |
| `osd_servo1_text_high` | `HIGH` | `1-16` characters, or `-` to clear |
| `osd_servo1_pwm_low` | `1300` | `500-2500` microseconds |
| `osd_servo1_pwm_high` | `1700` | `500-2500` microseconds |
| `osd_servo1_hysteresis` | `25` | `0-250` microseconds |
| `osd_servo1_state_pos` | Disabled default position | Standard encoded OSD position/profile value |

Example:

```text
set osd_servo1_text_low = GEAR DOWN
set osd_servo1_text_mid = GEAR MOVING
set osd_servo1_text_high = GEAR UP
set osd_servo1_pwm_low = 1300
set osd_servo1_pwm_high = 1700
set osd_servo1_hysteresis = 25
save
```

Inspect the effective configuration with:

```text
get osd_servo1
```

Use the onboard OSD CMS menu entry `SERVO1 STATE` to enable and position the element. Firmware exposes the additional item and its position through the normal OSD MSP data. A stock Betaflight App that does not know this custom element may label it as unknown; a companion App change would be required for a friendly graphical name and preview.

### Implementation files

| File | Responsibility |
| --- | --- |
| `src/main/flight/servos.c` | Tracks values submitted to physical servo output slots and exposes a read-only getter. |
| `src/main/flight/servos.h` | Declares the output PWM getter. |
| `src/main/osd/osd.h` | Defines the OSD item, state IDs, text size, and saved configuration fields. |
| `src/main/osd/osd.c` | Registers configuration versions and default texts, thresholds, and hysteresis. |
| `src/main/osd/osd_elements.c` | Selects the state, applies hysteresis, pads text, and renders the element. |
| `src/main/cli/settings.c` | Exposes text, threshold, hysteresis, and position settings. |
| `src/main/cms/cms_menu_osd.c` | Adds the `SERVO1 STATE` visibility/position entry. |
| `src/test/unit/osd_unittest.cc` | Covers hidden, low, middle, high, padding, and rising/falling hysteresis behavior. |

The tracking wrapper forwards exactly the same value to the existing `servoWrite()` driver. It does not change mixer calculations or deliberately modify servo timing or PWM values.

### Configuration migration impact

This feature increments:

```text
PG_OSD_CONFIG: 12 -> 13
PG_OSD_ELEMENT_CONFIG: 1 -> 2
```

Betaflight only restores a parameter group when its stored and firmware versions match. On first boot after flashing this change, general OSD configuration and OSD element positions will reset to defaults. Save `diff all` before flashing and restore the intended settings afterward. The three Servo 1 texts and thresholds use the defaults above unless explicitly configured.

### Servo OSD bench test

Bench-test with props removed:

1. Confirm that physical servo output 1 is resource-mapped to the intended pin.
2. Enable `SERVO1 STATE` and place it where it does not overlap another element.
3. Set three visibly different strings through CLI and run `save`.
4. Compare the OSD state with the Servo tab and, preferably, an oscilloscope or servo pulse meter.
5. Move through both boundaries slowly and verify hysteresis in both directions.
6. Verify direct jumps from low to high and high to low.
7. Verify that shorter strings fully replace longer strings.
8. Confirm that servo motion and endpoints are unchanged from the firmware without this feature.

A firmware build and this bench test do not establish flight safety.

## Build and validation

### Setup

From the repository root in a supported Linux build environment:

```bash
git submodule update --init --recursive
make configs
make arm_sdk_install
make arm_sdk_version
```

Expected compiler version:

```text
arm-none-eabi-gcc 13.3.1
```

### Unit test and target build

```bash
make -C src/test test_osd_unittest CC=gcc CXX=g++
make TOOLS_DIR=/home/butchas/src/betaflight/tools clean
make TOOLS_DIR=/home/butchas/src/betaflight/tools GEPRCF405
```

Expected artifact names for this snapshot:

```text
obj/betaflight_2025.12.2_STM32F405_GEPRCF405.hex
obj/main/betaflight_STM32F405_GEPRCF405.elf
```

### Validation status at documentation time

| Check | Result |
| --- | --- |
| `git diff --check` | Passed |
| Armed-check source audit | Passed; no new arming, motor, or failsafe change found |
| `make -C src/test test_osd_unittest CC=gcc CXX=g++` | Passed: 22 tests |
| `make TOOLS_DIR=/home/butchas/src/betaflight/tools clean` | Passed in Ubuntu WSL on an aarch64 host |
| `make TOOLS_DIR=/home/butchas/src/betaflight/tools GEPRCF405` | Passed with Arm GNU Toolchain 13.3.Rel1 (`arm-none-eabi-gcc 13.3.1`) |
| Firmware identity | ELF contains `2025.12.2`, `GEPRCF405`, and `Betaflight STM32F405` |
| Firmware artifacts | Produced and verified as Intel HEX plus a 32-bit ARM EABI5 ELF |
| Props-off functional test | Passed by the project owner with the Servo 1 state text operating as configured |

The validation build ran in an isolated WSL worktree on branch `codex/geprcf405-vtx-servo-osd-2025.12.2`. The existing WSL branches and their working changes were preserved. The firmware artifacts were copied to:

```text
/home/butchas/src/betaflight-builds/GEPRCF405/2025.12.2-vtx-servo1-osd/
```

Artifact SHA-256 checksums:

```text
add2ce8ac7996c1336a9e78351eba87c8e84ad88624b15ed5cd0920a127a6d31  betaflight_2025.12.2_STM32F405_GEPRCF405.hex
79a5b30fc118a0992ea35c0d2fdb0ced58691facd279109e160a763b4c2e4d46  betaflight_STM32F405_GEPRCF405.elf
```

The earlier `2026.6.0-alpha` artifact is superseded and must not be used for this `2025.12.2` requirement.

### Linux aarch64 SDK support

The historical implementation exists as:

```text
28c2c3d93 Add linux aarch64 ARM SDK toolchain URL
```

That commit is an ancestor of the documented validation branch. For `linux-aarch64`, `make arm_sdk_install` selects Arm GNU Toolchain `13.3.Rel1` for `aarch64-arm-none-eabi` and verifies checksum `303102d97b877ebbeb36b3158994b218`.

This is build-host support only. It does not change the MCU architecture or generated flight-controller runtime behavior.

## Flashing procedure

Do not flash hardware automatically. When a successful `GEPRCF405` artifact is available:

1. Remove props.
2. Save the existing configuration with `diff all`.
3. Use Betaflight Configurator or the Betaflight App.
4. Load the local `.hex` artifact.
5. Enable full chip erase when appropriate and flash manually.
6. Restore the saved configuration, accounting for the new OSD settings and reset OSD parameter groups.
7. Run `version` and `status` and confirm the expected custom commit/build identity.
8. Complete the VTX and Servo 1 OSD bench tests before any field use.

## Rollback

Revert the VTX commits in reverse order if all three VTX customizations must be removed:

```bash
git revert fbfa63c21
git revert 9f0eb1a8a
git revert 5372c2968
```

After the Servo 1 OSD feature is committed, revert its commit with `git revert <servo-osd-commit>`. At the documented snapshot it is still an uncommitted working-tree change, so remove it only with a reviewed, targeted patch that preserves unrelated work.

After any rollback, rebuild `GEPRCF405`, restore or reconfigure OSD positions as required, and repeat the relevant props-off bench tests.
