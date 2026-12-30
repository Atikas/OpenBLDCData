# Open BLDC Motor Test-Bench Dataset for Vibration and Current Analysis

[![Buy Me a Coffee](https://img.shields.io/badge/Buy_Me_a_Coffee-FFDD00?style=flat&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/atikas)

## Introduction

### Motivation and Scope

This dataset is intended to support research and engineering work on practical
condition monitoring of BLDC motor systems. BLDC motors are widely used in
automation, robotics, ventilation, pumps, electric mobility, and other compact
electromechanical systems, but openly available BLDC datasets with synchronized
vibration, current, speed-related pulse information, and documented operating
conditions remain limited. This repository is created to reduce that gap by
providing raw measurements collected from a transparent and reproducible
test-bench arrangement.

The test bench used to collect the recordings is shown below.

![Test bench](images/test-bench.jpg)

A central idea of this dataset is that the measurement chain is based on a
low-cost and low-power acquisition device rather than on laboratory-grade
industrial instrumentation only. The use of an RP2350-based microcontroller, ADXL355
accelerometers, and INA226 electrical sensing reflects the type of hardware that
can plausibly be embedded near real machines, deployed in multiple locations,
or used in cost-sensitive industrial monitoring systems. This is important
because many condition-monitoring methods work well under ideal laboratory
conditions but become difficult to transfer when the sensing platform is too
expensive, power-hungry, or impractical for distributed use.

The recordings are therefore aimed at realistic algorithm development: signal
processing, feature extraction, anomaly detection, fault classification, sensor
fusion, robustness testing, and evaluation of models under non-ideal acquisition
conditions. The presence of sampling-time jitter, different motor loads,
different speed regimes, alternative power sources, a baseline noise recording,
and environmentally contaminated `ENV` recordings makes the dataset useful for
studying not only clean fault signatures, but also the measurement artifacts and
disturbances that appear in practical deployments.

Potential uses of the dataset include:

- Multimodal fault diagnosis using vibration, current, and rotational-speed data.
- Anomaly detection and self-supervised representation learning with limited labels.
- Domain adaptation across motor units, speeds, loads, power sources, and environmental conditions.
- Calibration and validation of physics-based models and digital twins.
- Signal reconstruction, denoising, missing-sample recovery, and sampling-jitter compensation.
- Virtual sensing of speed, load, or machine condition from a reduced set of measured channels.
- Development of edge condition-monitoring methods for resource-constrained acquisition hardware.
- Reproducible laboratory exercises in signal processing, machine diagnostics, and condition monitoring.

### Data Acquisition Components

This section describes the microcontroller and sensors used to collect vibration and electrical measurements, together with their connections in the test bench.

![Data-acquisition component diagram](images/aparatus_diagram.png)

The recordings were collected with two versions of the acquisition firmware.
Settings marked `v1` and `v2` below refer to these versions, which are described
in [Acquisition Firmware Versions](#acquisition-firmware-versions).

#### 02 – RP2350 wiring (firmware v2, 3 × ADXL355)

[![RP2350 pin assignments for three ADXL355 accelerometers, the INA226, the onboard LCD and the BD10LR tachometer signal](images/02_Signals.png)](images/02_Signals.svg)

#### Microcontroller

Data acquisition was performed using a [Waveshare RP2350-LCD-0.96](https://www.waveshare.com/rp2350-lcd-0.96.htm), a Pico-compatible board based on the Raspberry Pi RP2350A. It has a 0.96-inch 160 × 80 IPS LCD, 26 GPIO pins, and SPI, I²C, UART, and 12-bit ADC interfaces for the test-bench sensors. The LCD was not needed for data acquisition, but it was useful during setup and experiments. While the LCD mode is switched on, the firmware does not stream data over USB. The device produces a small sampling-time jitter. See [`sampling_validation.ipynb`](src/sampling_validation.ipynb) for a detailed validation of the sampling intervals of firmware v1 recordings.

![Waveshare RP2350-LCD-0.96 data-acquisition device](images/RP2350.png)

#### ADXL355 Accelerometers

Vibration was measured with two [ADXL355](<adxl354_adxl355.pdf>) three-axis MEMS accelerometers. One sensor was mounted on the front bearing ring and the other on the rear bearing ring. Both sensors were connected to the RP2350 through SPI. 

Recordings made from 14 December 2026 include a third ADXL355, mounted on the
test-bench structure and not on the motor. It records the vibration of the
bench itself, so that vibration transmitted through the bench can be told apart
from vibration measured at the bearings. It shares the SPI bus and the `SYNC`
signal with the two bearing sensors and uses the same settings; see
[Test-Bench Accelerometer and Sensor Temperature](#test-bench-accelerometer-and-sensor-temperature).

![ADXL355 accelerometer](images/ADXL355.png)

The active firmware settings and key ADXL355 characteristics from the [ADXL354/ADXL355 data sheet](<adxl354_adxl355.pdf>) are listed below.

| Parameter | Value | Source |
| --- | --- | --- |
| Measurement range | ±4 g | Firmware setting |
| Output data rate | v1: 2 kHz; v2: 4 kHz | Firmware setting |
| Low-pass filter corner frequency | v1: 500 Hz; v2: 1 kHz | Firmware setting |
| High-pass filter | Disabled | Firmware setting |
| Acceleration output | 20-bit signed raw values | Firmware setting |
| Sensor mode | Measurement mode | Firmware setting |
| SPI bus | 4-wire SPI, Mode 0; v1: 600 kHz; v2: 7.5 MHz | Firmware setting |
| SPI chip-select pins | GPIO 17 for the rear-bearing sensor, GPIO 20 for the front-bearing sensor, and GPIO 21 for the test-bench sensor | Firmware setting |
| Synchronization | v1: none (internal synchronization); v2: external synchronization with interpolation filter and internal clock (`EXT_SYNC = 10`, `EXT_CLK = 0`) | Firmware setting |
| `SYNC` signal (v2 only) | 4 kHz, 10 µs pulse from RP2350 GPIO 22 to the `DRDY` pins of all sensors | Firmware setting |
| Data-ready handling | v1: `DATA_RDY` status bit is polled with an 800 µs timeout; v2: `DATA_RDY` is routed to `INT1` (GPIO 26 for the rear-bearing sensor, GPIO 27 for the front-bearing sensor, GPIO 28 for the test-bench sensor), and the falling edge on GPIO 26 triggers the read of all sensors | Firmware setting |
| Sensitivity at the configured ±4 g range | 128,000 LSB/g typical, or 7.8 µg/LSB | Data sheet |
| ADC resolution | 20 bits | Data sheet |
| Noise spectral density | 22.5 µg/√Hz at ±2 g; 25 µg/√Hz at ±8 g. The data sheet does not specify a separate typical value for ±4 g. | Data sheet |
| 0 g offset drift over temperature | 0.15 mg/°C maximum | Data sheet |
| Cross-axis sensitivity | 1% | Data sheet |
| Operating temperature range | −40°C to +125°C | Data sheet |
| Typical current in measurement mode | 200 µA with the internal LDO enabled | Data sheet |

In firmware v2 both accelerometers produce each sample for the same `SYNC`
edge, so the two sensors can be compared sample by sample. According to the
data sheet, the interpolation filter used in this mode increases the group
delay and the attenuation near the band edge compared with internally
synchronized operation. The delay is the same for both sensors. The same
applies to the test-bench sensor in the recordings that include it.

#### INA226 Current Sensor

Electrical measurements were made with an INA226 current and power monitor placed before the BLDC motor driver. It records the shunt voltage, bus voltage, and current. The INA226 is connected to the RP2350 through I²C0 at address `0x40` and a bus speed of 400 kHz.

| Parameter | Firmware v1 | Firmware v2 |
| --- | --- | --- |
| Shunt resistor | 2 mΩ (`R002`) | 10 mΩ (`R010`) |
| Maximum expected current | 10 A | 10 A |
| Shunt-voltage scale (`shunt_raw`) | 2.5 µV/LSB = 1.25 mA/LSB | 2.5 µV/LSB = 0.25 mA/LSB |
| Current scale (`curr_raw`) | 305.18 µA/LSB | 305.18 µA/LSB |
| Bus-voltage scale (`bus_raw`) | 1.25 mV/LSB | 1.25 mV/LSB |
| Calibration register | 8388 | 1678 |
| Measurable current range | ±41 A | ±8.19 A |
| Averaging | 1 sample | 1 sample |
| Bus-voltage conversion time | 588 µs | 140 µs |
| Shunt-voltage conversion time | 588 µs | 204 µs |
| Operating mode | Continuous shunt- and bus-voltage conversion | Continuous shunt- and bus-voltage conversion |
| Register read-out | All three registers are read in every 1 ms cycle | The three registers are read in turn in the background |
| Effective update rate | about 835 Hz | about 2000 Hz |

> **Note.** Firmware v1 files have 1000 rows per second, but the INA226 delivers a new reading
> only about 835 times per second (one every ~1.2 ms); the rows in between repeat the
> previous value. `shunt_raw`, `bus_raw` and `curr_raw` are therefore valid only for
> components below about 418 Hz. Firmware v2 files have 4000 rows per second and each
> INA226 register is refreshed about 2000 times per second (one reading every ~0.5 ms),
> so these columns are valid for components below about 1000 Hz.

![INA226 current sensor](images/INA226.png)

### 3D-Printed Construction Parts

The `3d_prints/` directory contains the STL files used to 3D print the test-bench
mounts and other mechanical parts. The files can be used to reproduce or modify
the mechanical setup shown in the test-bench image above and should be used with
the hardware components listed below. The parts in the current test bench were
printed from PLA.

### Hardware Components

The main hardware components are:

| Component | Model / description |
| --- | --- |
| Motor driver | [BD10LR BLDC](<BLD-120A updated(BD10LR).pdf>) |
| Motor under test (MUT), units 0–3 | [STEPPERONLINE BLDC Motor 57BYA54-24-01](<57BYA54-24-01.pdf>) |
| Motor under test (MUT), units 4–7 | [STEPPERONLINE BLDC Motor 57BLY54-24-01](<57BLY54-24-01.pdf>) |
| Motor under test (MUT), unit 8 | [STEPPERONLINE BLDC Motor 57BYA74-24-01](https://files.omc-stepperonline.com/57BYA74-24-01.pdf) |
| Load | [Beijing Haibohua Hysteresis Brake AHB-05M-L](<AHB-05M.pdf>) |
| Battery supply | NP-12-1.2Ah lead-acid battery, 2x in series |
| Laboratory power supply | UNIT-T UTP3305 |

### MUT Parameters

Units 0–3 use the STEPPERONLINE 57BYA54-24-01, units 4–7 use the 57BLY54-24-01,
and unit 8 uses the 57BYA74-24-01. All three models have a ⌀57 mm frame and
a ⌀8 × 21 mm shaft. The motor body is 53.5 mm long on units 0–7 and 73.5 mm
long on unit 8.

| Parameter | 57BYA54-24-01 (units 0–3) | 57BLY54-24-01 (units 4–7) | 57BYA74-24-01 (unit 8) |
| --- | --- | --- | --- |
| Phase | 3 | 3 | 3 |
| Poles | 4 | 4 | 4 |
| Rated voltage | 24 V | 24 V | 24 V |
| Rated torque | 0.16 Nm | 0.16 Nm | 0.32 Nm |
| Rated power | 50 W | 67 W | 101 W |
| Rated speed | 3000 +/- 10% rpm | 4000 +/- 10% rpm | 3000 +/- 10% rpm |
| Rated current | 2.90 A | 4.1 +/- 10% A | 5.70 A |
| No-load speed | 3800 +/- 10% rpm | 5100 +/- 10% rpm* | 3650 +/- 10% rpm |
| Resistance per phase | 1.02 +/- 10% Ohms | 0.60 +/- 10% Ohms (25 °C) | 0.43 +/- 10% Ohms (25 °C) |
| Inductance per phase | 2.61 +/- 20% mH | 1.40 +/- 20% mH (1 kHz) | 1.18 +/- 20% mH (1 kHz) |
| Back EMF constant | 4.50 +/- 5% V/krpm | 3.2 V/krpm | 4.80 +/- 5% V/krpm |
| Winding connection (datasheet drawing) | Delta | Star | Delta |
| Shaft | ⌀8 mm with a 7.5 mm flat | ⌀8 mm round | ⌀8 mm with a 7.5 mm flat |

Values for 57BLY54-24-01 are taken from the manufacturer's datasheet
[`57BLY54-24-01.pdf`](<57BLY54-24-01.pdf>). \*The no-load speed is not given in
the datasheet; it is taken from the manufacturer's
[product page](https://www.omc-stepperonline.com/24v-4000rpm-0-16nm-67w-4-1a-ф57x53-5mm-brushless-dc-motor-57bly54-24-01).

### Bearing Geometry

| Parameter | Front bearing (608ZZ) | Rear bearing (606ZZ) |
| --- | --- | --- |
| Bore × outer diameter × width | 8 × 22 × 7 mm | 6 × 17 × 6 mm |
| Number of balls (counted on the opened bearing) | 7 | 7 |
| Ball diameter (measured with a caliper) | 3.95 mm | 3.16 mm |
| Nearest standard ball size | 3.969 mm (5/32 in) | 3.175 mm (1/8 in) |
| Pitch diameter (not measured, mean of bore and outer diameter) | 15.0 mm | 11.5 mm |

The characteristic bearing frequencies that follow from this geometry are
evaluated in
[`Limitations/BearingFrequencies.ipynb`](Limitations/BearingFrequencies.ipynb).

### Faults

#### Front bearing fault

The front bearing is a 608ZZ (8 × 22 × 7 mm) deep-groove ball bearing. A rolling-element fault was introduced by grinding the surface of one of the seven 3.969 mm balls. This produces repeated impacts at twice the ball-spin frequency (2 × BSF). Fault validation is documented in [`src/bearing_fault_validation.ipynb`](src/bearing_fault_validation.ipynb).

![Front bearing 608ZZ — ball defect](images/bearing_front_ball.jpg)

An outer-race fault condition is also being prepared (WIP).

![Front bearing 608ZZ — outer race](images/bearing_front_outher.jpg)

#### Rear bearing fault

The rear bearing is a 606ZZ (6 × 17 × 6 mm) deep-groove ball bearing. A rolling-element fault was introduced by grinding the surface of one of the balls.

![Rear bearing 606ZZ — ball defect](images/bearing_rear_ball.jpg)

#### Shaft misalignment

The shaft misalignment fault was introduced by setting a 2.5° angular
offset between the motor shaft and the coupled load shaft. 

![Shaft misalignment](images/misalignment.jpg)

#### Loose motor mount

After recording motor 0, the operator found that the motor mounting bolts
were insufficiently tightened. The looseness was unintentional, and the
tightening torque is unknown. The recordings originally labeled `healthy02`
in commit `6b1bae1` are now labeled `loose_mount02`. Exclude these recordings
from the healthy baseline.

The [loose mount dataset](data/v2/loose_mount02/) contains 104 recordings
(52 CW and 52 CCW), each paired with a temperature CSV. At 1500 rpm CW,
a strong vibration peak near 177 Hz appeared at all five fixed brake currents.
The recordings alone cannot establish whether the loose bolts caused this peak.

### Data Files

CSV files are stored in the `data/` directory.

Most file names follow this structure:

```text
analize_<state><id>[_quality]_<speed>rpm_<load-current>mA[_<direction>][_<axis-angle>][_<rotor-start>]_<power-source>.csv
```

Examples:

```text
analize_healthy16_ENV_1000rpm_64mA_bat.csv
analize_healthy33_500rpm_38mA_cw_rs_mait.csv
analize_healthy33_1000rpm_64mA_ccw_p30deg_rn_mait.csv
analize_loose_mount02_1500rpm_64mA_cw_0deg_rs_mait.csv
```

The `<state>` field identifies the MUT health state. The dataset covers the
following MUT health states. Per-state file counts and sizes are available in
[`src/data_summary.ipynb`](src/data_summary.ipynb).

| State | Status | Description |
| --- | --- | --- |
| healthy | 100% | Reference operating condition without the faults. |
| front_ball | 100% | Fault condition associated with the front bearing. |
| rear_ball | 100% | Fault condition associated with the rear bearing. |
| misalignment | 100% | Fault condition associated with shaft misalignment. |
| loose_mount | Supplementary | Insufficiently tightened motor mounting bolts on unit 0. |
| demag | WIP | Fault condition associated with weakened motor magnets. |
| brakebearing | 100% | Healthy MUT recorded while the load brake had a degraded bearing. |

The number `<id>` immediately following the `<state>` label encodes both the 
motor unit and the experiment number.
The first digit(s) indicate the motor unit, and the last digit indicates the
experiment number with same conditions. For example, `10` means motor 1, 
experiment 1; `25` means motor 2, experiment 6. The fault conditions were kept 
identical across motor units `1`, `2`, and `3`.

IDs beginning with `0`, `1`, `2`, or `3` identify the 57BYA54-24-01
(for example, `healthy03`). IDs beginning with `4`, `5`, `6`,
or `7` identify the 57BLY54-24-01 (for example, `healthy72`).
IDs beginning with `8` identify the 57BYA74-24-01
(for example, `healthy82`). See [MUT Parameters](#mut-parameters).
The same faulty 608ZZ front bearing, the same faulty 606ZZ rear bearing, and the
same 2.5° angular misalignment setup were used for each motor.

Recordings whose `<id>` ends in `2` or `3` were collected with acquisition
firmware v2 (4 kHz record rate, synchronized accelerometers, 10 mΩ current
shunt). All other recordings were collected with firmware v1 (1 kHz record
rate). See [Acquisition Firmware Versions](#acquisition-firmware-versions)
before combining recordings from both versions.

The `<speed>rpm` field indicates the approximate MUT speed setpoint. The
main dataset covers operating speeds of 500, 1000, and 1500 rpm. Additional
recordings at 2000, 2500, and 3000 rpm are provided as supplementary data and
are limited to brake currents of 96 mA and 128 mA. The exact rotational speed can be
calculated from the `pg_rpm` pulse signal, where six pulses correspond to one
full mechanical revolution. A Python example of this calculation is provided in
[`src/RPM_calculation.ipynb`](src/RPM_calculation.ipynb).

The `<load-current>mA` field gives the current of the hysteresis brake coil
that loads the MUT. The brake torque does not depend linearly on this current,
so the current identifies the load setting only and is not a measure of the
motor load. The recordings use the following brake currents:

| `<load-current>` value | Brake current |
| --- | --- |
| `0mA` | 0 mA (brake off) |
| `19mA` | 19 mA |
| `38mA` | 38 mA |
| `64mA` | 64 mA |
| `96mA` | 96 mA |
| `128mA` | 128 mA |
| `150mA` | 150 mA |
| `170mA` | 170 mA |

In a `0mA` recording the brake power supply output is switched off, so the
brake coil carries no current.

In a recording made while the speed or the load changes, the corresponding
field gives the start and end values instead of one value. These recordings
are described in [Speed and Load Ramps](#speed-and-load-ramps).

| Field | Meaning | Example |
| --- | --- | --- |
| `var<start>to<end>rpm` | The speed setpoint changes from `<start>` to `<end>` rpm during the recording. | `analize_healthy33_var500to3000rpm_38mA_cw_rs_mait.csv` |
| `var<start>to<end>mA` | The load current changes from `<start>` to `<end>` mA during the recording. | `analize_healthy33_1000rpm_var19to128mA_cw_rs_mait.csv` |

The optional `<direction>` field indicates the direction of rotation. It is
described in [Direction of Rotation](#direction-of-rotation).

| `<direction>` value | Meaning |
| --- | --- |
| `cw` | Forward rotation. |
| `ccw` | Reverse rotation. |
| No field | Recorded before this field was introduced; forward rotation, as for `cw`. |

The optional `<axis-angle>` field gives the angular position, in degrees, at
which the rotor is physically attached to the motor. Positive angles are
prefixed with `p` and negative angles with `m`.

| `<axis-angle>` value | Meaning |
| --- | --- |
| `0deg` | 0° |
| `p15deg`, `p30deg`, `p60deg`, `p75deg`, `p90deg` | +15°, +30°, +60°, +75°, +90° |
| `m15deg`, `m30deg`, `m60deg`, `m75deg`, `m90deg` | −15°, −30°, −60°, −75°, −90° |
| No field | The rotor was attached at a random, undocumented position. |

The optional `<rotor-start>` field indicates whether the recording starts at
the reference rotor position. It is described in
[Rotor-Synchronized Recording Start](#rotor-synchronized-recording-start).

| `<rotor-start>` value | Meaning |
| --- | --- |
| `rs` | Rotor synchronized: the recording starts at the reference rotor position. |
| `rn` | Rotor not synchronized: the recording starts at an arbitrary rotor position. |
| No field | Recorded before this field was introduced; the recording starts at an arbitrary rotor position, as for `rn`. |

The `<power-source>` suffix identifies the motor power source:

| Suffix | Motor power source |
| --- | --- |
| `bat` | Two NP-12-1.2Ah lead-acid batteries connected in series. |
| `mait` | UNIT-T UTP3305 laboratory power supply. |

## Optional Quality Parameter

The `[_quality]` part of the file-name structure is an optional parameter that
describes signal quality. 

| `<quality>` value | Meaning | Description |
| --- | --- | --- |
| `ENV` | Environmental contamination | The recording contains environmental disturbances, such as footsteps, wind, nearby transport, or structural vibrations transmitted through the surroundings. |
| `SF` | Sensor failure or drift | The recording is affected by a sensor failure or sensor drift. |
| No label | Clean signal | No significant environmental contamination, sensor failure, or sensor drift was identified in the recording. |

## Baseline

The dataset also includes a baseline recording, `data/analize_0rpm_0mA.csv`,
captured with the test bench switched off. This file represents the background
sensor noise of the measurement chain without motor rotation or load current.

## CSV Columns

Each CSV file uses the following columns:

| Column | Description |
| --- | --- |
| `t_us` | Sample timestamp in microseconds. Firmware v1: time of the 1 kHz timer tick that started the read. Firmware v2: time of the data-ready edge of the rear-bearing accelerometer; the nominal period is exactly 250 µs and the recorded values scatter around it by about ±10 µs. |
| `ax`, `ay`, `az` | ADXL355 vibration sensor axes measured on the front bearing ring, bearing type 608ZZ 8x22x7. |
| `ax1`, `ay1`, `az1` | ADXL355 vibration sensor axes measured on the rear bearing ring, bearing type 606ZZ 6x17x6. |
| `ax2`, `ay2`, `az2` | ADXL355 vibration sensor axes measured on the test-bench structure. Present only in recordings made with the third accelerometer; see [Test-Bench Accelerometer and Sensor Temperature](#test-bench-accelerometer-and-sensor-temperature). |
| `shunt_raw` | Raw INA226 shunt-voltage reading from the current sensor placed before the BLDC motor driver, 2.5 µV/LSB. Current in mA: `shunt_raw × 1.25` for firmware v1 (2 mΩ shunt), `shunt_raw × 0.25` for firmware v2 (10 mΩ shunt). |
| `bus_raw` | Raw INA226 bus-voltage reading from the current sensor placed before the BLDC motor driver, 1.25 mV/LSB. |
| `curr_raw` | Raw INA226 current reading from the current sensor placed before the BLDC motor driver, 305.18 µA/LSB in both firmware versions. |
| `pg_rpm` | Square-wave pulse signal from the BLD10LR motor driver PG (pulse generator) output, used as a tachometer signal. Logic levels: 0/1. Six pulses correspond to one full mechanical revolution. |
| `seq` | Sample sequence counter (16-bit, wraps at 65535). Firmware v1 counts timer ticks; firmware v2 counts accelerometer data-ready events. A gap in `seq` indicates lost samples. |
| `dt` | Time difference between samples; use this together with `t_us` to account for the small sampling-time jitter. |

## Acquisition Firmware Versions

The recordings were collected with two versions of the acquisition firmware.
The version is identified by the last digit of the `<id>` field in the file
name (see [Data Files](#data-files)):

| Firmware | Recordings |
| --- | --- |
| v1 | All other recordings, for example `healthy10`, `healthy11`, `healthy15` |
| v2 | `<id>` ends in `2` or `3`, for example `brakebearing12`, `healthy33` |

Firmware v2 was introduced to synchronize the two accelerometers, to widen the
usable vibration bandwidth, and to improve the current measurement. The main
differences are summarized below; the sensor sections give the details.

| Property | Firmware v1 | Firmware v2 |
| --- | --- | --- |
| Record rate | 1 kHz | 4 kHz |
| Sample trigger | RP2350 timer | ADXL355 data-ready signal (`INT1`) |
| Accelerometer synchronization | None. Each sensor runs on its internal clock and is read one after the other | Both sensors are locked to a common 4 kHz `SYNC` pulse generated by the RP2350 |
| Time offset between the two accelerometers | Varies during a recording, up to about 250 µs observed | Constant, within about 16 µs |
| ADXL355 output data rate / low-pass corner | 2 kHz / 500 Hz | 4 kHz / 1 kHz |
| ADXL355 SPI clock | 600 kHz | 7.5 MHz |
| `t_us` | Time of the timer tick | Time of the data-ready edge of the rear-bearing sensor |
| INA226 shunt resistor | 2 mΩ | 10 mΩ |
| INA226 conversion time (bus + shunt) | 588 µs + 588 µs | 140 µs + 204 µs |
| INA226 effective update rate | About 835 Hz | About 2000 Hz |

The two versions produce the same CSV columns, but the recordings are not
directly comparable sample by sample: the record rate, the vibration bandwidth,
and the scale of `shunt_raw` are different. Firmware v2 files are about four
times larger for the same duration.

### Test-Bench Accelerometer and Sensor Temperature

Recordings made from 14 December 2026 were collected with an extended
firmware v2 that reads a third ADXL355 and reports the temperature of all
three sensors. The `<id>` rule above is unchanged; these recordings are
identified by the `ax2`, `ay2`, `az2` columns and by a companion temperature
file. All other columns keep their meaning, so these files can be used
together with earlier firmware v2 files by ignoring the additional columns.

The third sensor is configured exactly like the two bearing sensors (±4 g,
4 kHz output data rate, external synchronization with interpolation filter) and
is locked to the same `SYNC` pulse, so its samples belong to the same instants
as the samples of the bearing sensors. Its chip select is GPIO 21 and its
`INT1` output is connected to GPIO 28.

Each such recording has a companion file with the same name and the suffix
`_temperature`, for example
`analize_healthy33_500rpm_19mA_cw_rs_mait_temperature.csv`. It holds one row
per second:

| Column | Description |
| --- | --- |
| `t_us` | Timestamp in microseconds on the same time base as the main CSV file; the value equals the `t_us` of the sample with which the temperature was read. |
| `adxl_cs17_temp_c` | Temperature of the rear-bearing ADXL355 in °C. |
| `adxl_cs20_temp_c` | Temperature of the front-bearing ADXL355 in °C. |
| `adxl_cs21_temp_c` | Temperature of the test-bench ADXL355 in °C. |

The values come from the internal 12-bit temperature sensor of each ADXL355,
which is read in the same SPI transfer as the acceleration. They are converted
with the nominal slope of −9.05 LSB/°C and a per-sensor offset from a
single-point calibration on 14 December 2026, when the bench was idle at an
ambient temperature of 24 °C. The slope was not calibrated, and the bearing
sensors may have been slightly warmer than ambient during the calibration.
The values are therefore best used to follow temperature changes during and
between recordings; the absolute temperature is only approximate.

### Rotor-Synchronized Recording Start

The recording software used with firmware v2 can start every recording at the
same rotor position. This is a property of the recording software, not of the
firmware, so it is marked separately in the file name by the `<rotor-start>`
field (see [Data Files](#data-files)) and not by the `<id>` field. The CSV
columns and their meaning are the same for `rs`, `rn`, and unmarked files.

The rotor position is taken from the `pg_rpm` signal. The software counts the
rising edges of this signal continuously, and six rising edges correspond to
one mechanical revolution. An `rs` recording starts with the sample in which a
rising edge appears, and only every sixth rising edge is used as a start
point, so all `rs` recordings of one measurement session start at the same
rotor angle. In an automatic series of
recordings the software waits for this position after the speed and the load
have settled.

Three limitations apply:

- The PG output has no index pulse, so the reference position is relative. It
  is the same for all recordings of one continuous measurement session, but it
  is a different, unknown angle after the acquisition device is reconnected.
  `rs` recordings from different sessions are therefore not aligned to each
  other.
- The reference position is the same only for recordings made in one direction
  of rotation. The edge counter does not follow a reversal of the motor, so
  `cw` and `ccw` recordings are not aligned to each other, even within one
  session.
- The six PG pulses of a revolution cannot be told apart, so the position is
  known only while no sample is lost. If samples are lost during an automatic
  series, the software stops the series instead of recording with an unknown
  position.

With the same software the length of a constant-speed recording is set as a
number of rotor revolutions counted on the `pg_rpm` signal (1000 by default)
and not as a time. The duration of such a recording therefore depends on the
speed, for example about 120 s at 500 rpm and about 20 s at 3000 rpm. Only the
start of the recording is aligned to the rotor position; the recording ends
shortly after the last counted revolution.

### Direction of Rotation

The recording software can run the motor in both directions. The direction is
selected with the run command of the motor driver, which is sent over RS-485:
`cw` is the driver's forward command and `ccw` is its reverse command. The
direction is given by the `<direction>` field of the file name (see
[Data Files](#data-files)). Recordings without this field were made with the
forward command and correspond to `cw`.

The direction cannot be read from the recorded signals alone. The `pg_rpm`
signal is a single pulse train with six pulses per revolution in both
directions, so the file name is the only record of the direction.

In an automatic series with both directions, all selected recordings are made
first in the `cw` direction and then repeated in the `ccw` direction. Before
the reversal the motor is stopped, the standstill is confirmed by the driver,
and the brake is switched off. The motor is then started in the other
direction, and the load and speed are set and allowed to settle again before
the next recording starts.

### Speed and Load Ramps

Besides recordings at a constant speed and load, the recording software can
record a ramp, in which either the speed or the load changes during the
recording. Ramps are marked in the file name by a `var<start>to<end>` field
(see [Data Files](#data-files)). The CSV columns are the same as in the other
recordings.

| Ramp | Changing quantity | Constant quantity | Values used |
| --- | --- | --- | --- |
| Speed ramp | Speed setpoint | Load current | 500 → 3000 rpm and 3000 → 500 rpm |
| Load ramp | Load current of the brake | Speed setpoint | 19 → 128 mA and 128 → 19 mA |

A ramp is linear in time, and an increasing ramp and the corresponding
decreasing ramp have the same length. The length is set through the same
revolution setting as for constant-speed recordings, at 60 s per 1000
revolutions: 60 s with the default setting of 1000, 30 s with 500. A ramp is
controlled by time and not by a revolution count, so the number of revolutions
in the file differs from the setting. A 500 → 3000 rpm ramp of 60 s, for
example, contains about 1750 revolutions.

The ramp is produced in steps:

- **Speed ramp.** The recording starts after the start speed has settled. A new
  speed setpoint is then sent to the driver about once per second, which is
  about 42 rpm per step for a 500 → 3000 rpm ramp of 60 s. The driver follows
  each new setpoint with its own acceleration, so the actual speed is smoother
  than the setpoint. It should be calculated from the `pg_rpm` signal.
- **Load ramp.** The recording starts after the start current and the speed
  have settled. The brake current is then changed in steps of 1 mA, which is
  the resolution of the brake power supply.

After the last step the software waits for up to 3 s until the driver reports
the end speed, or the power supply reports the end current, and then stops the
recording. A ramp recording is therefore slightly longer than its nominal
length and ends with a short part at the end value. The setpoint itself is not
recorded in the file.

With rotor synchronization (`rs`), a ramp starts at the reference rotor
position like any other recording.

## License

The data and documentation in this repository are licensed under the Creative
Commons Attribution 4.0 International License (CC BY 4.0).
Full license text: https://creativecommons.org/licenses/by/4.0/legalcode.

You may use, copy, distribute, and adapt the data only if you give appropriate
credit to the author.

Recommended citation:

> Robertas Ūselis. Open BLDC Motor Test-Bench Dataset for Vibration and Current Analysis. 2026. https://github.com/Atikas/OpenBLDCData.
> License: CC BY 4.0.

If you modify the data, indicate that changes were made.

## FAIR Principles

This dataset is designed to align with the [FAIR data principles](https://www.go-fair.org/fair-principles/) (Findable, Accessible, Interoperable, Reusable):

| Principle | How it is addressed |
| --- | --- |
| **Findable** | The dataset is publicly hosted on GitHub at https://github.com/Atikas/OpenBLDCData. File names encode experimental conditions, making individual recordings easy to identify without opening the files. |
| **Accessible** | All data files are openly available without authentication. The repository can be cloned or individual files downloaded directly via standard HTTPS. |
| **Interoperable** | Data is stored in plain CSV format with clearly named columns and explicit timestamp information. No proprietary software or format is required to read the files. |
| **Reusable** | Each file is accompanied by a documented measurement setup, hardware description, column definitions, and operating conditions in this README. The dataset is released under CC BY 4.0, which permits broad reuse with attribution. |

<!-- > **Note:** A persistent identifier (DOI) has not yet been assigned. For long-term citability and formal publication, archiving the dataset on a repository such as [Zenodo](https://zenodo.org) is recommended. -->

## Collaboration

If your research requires operating conditions or measurements that are not
currently included in the dataset, please open a GitHub issue describing the
data you need. I am open to collaboration and may be able to collect additional
measurements using this test bench.

## Support

If you find this dataset useful, consider [supporting the project](https://buymeacoffee.com/atikas).
Your contribution helps fund additional motors, bearings, test-bench improvements,
and future dataset releases.

<a href="https://buymeacoffee.com/atikas">
  <img src="images/buymeacoffe-code.png" alt="Buy Me a Coffee QR code" width="180" height="180">
</a>
