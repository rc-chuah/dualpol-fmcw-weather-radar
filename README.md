# dualpol-fmcw-weather-radar

[![Software License: MPL-2.0](https://img.shields.io/badge/Software_License-MPL_2.0-orange.svg)](LICENSE-SOFTWARE)
[![Hardware License: CERN-OHL-W-2.0](https://img.shields.io/badge/Hardware_License-CERN--OHL--W--2.0-blue.svg)](LICENSE-HARDWARE)
[![Rust](https://img.shields.io/badge/DSP-Rust_2024-darkred.svg)](Cargo.toml)
[![ESP32-S3](https://img.shields.io/badge/Firmware-ESP32--S3_AHRS%2FGPS-green.svg)](firmware/platformio.ini)
[![Bands](https://img.shields.io/badge/Bands-24%20%7C%2060%20%7C%2077%20GHz_SRD%2FISM-brightgreen.svg)](#globally-license-exempt-srd--ism-frequency-bands)
[![Format](https://img.shields.io/badge/Output-CF%2FRadial_1.4_NetCDF-purple.svg)](#exported-weather-radar-products)

**Globally license-exempt SRD/ISM (24/60/77 GHz) 360-degree motorized dual-polarization FMCW parabolic dish weather radar with ESP32-S3 GPS/IMU stabilization, real-time Rust 2024 DSP, ZPHI rain-attenuation correction, and Py-ART HUD.**

---

## System Architecture

```text
+-------------------------------------------------------------------------+
|                  360-DEGREE MOTORIZED PARABOLIC TURRET                  |
|                                                                         |
|   [ Orthogonal H+V FMCW Front-Ends (24 / 60 / 77 GHz) @ Prime Focus ]   |
|                                   |                                     |
|                          LVDS High-Speed Bus                            |
|                                   v                                     |
|                        [ DCA1000EVM FPGA Board ]                        |
|                                   |                                     |
|                     1000Base-T Gigabit Slip Ring                        |
|                                   |                                     |
|   [ NEMA 17 + TMC2209 ] <--- [ ESP32-S3 ] <--- [ AS5600 + A3144 Hall ]  |
|   [ Elevation Stepper ]           |        <--- [ BNO085 9-DOF AHRS ]   |
|                                   |        <--- [ u-blox NEO-M9N GPS ]  |
+-----------------------------------|-------------------------------------+
                                    |
                     UDP Ports 4098 (I/Q) & 4099 (Pose)
                                    v
+-------------------------------------------------------------------------+
|                 REAL-TIME RUST 2024 DSP ENGINE (main.rs)                |
|                                                                         |
|  1. 1D Range-FFT + 2D Doppler-FFT + Vehicle Velocity Clutter Notch      |
|  2. Dual-Pol Covariance: DBZ, VEL, WIDTH, ZDR, PHIDP, KDP, RHOHV        |
|  3. ZPHI (PhiDP) Tropical Rain Attenuation Correction                   |
|  4. Fuzzy-Logic Hydrometeor Classification (HID: 0-5)                   |
|  5. CF/Radial 1.4 NetCDF Sweep Writer (./sweeps/*.nc)                   |
+-----------------------------------|-------------------------------------+
                                    |
                                    v
+-------------------------------------------------------------------------+
|                 PYTHON AUTOMATION & LIVE CHASE HUD                      |
|                                                                         |
|  - radar_boot_launcher.py : FPGA/UART startup & clean Ctrl+C shutdown   |
|  - sweep_archiver.py      : Rolling .tar.gz volume archival & disk guard|
|  - live_ppi_hud.py        : Live 4-panel Py-ART PPI & RHI viewer        |
+-------------------------------------------------------------------------+
```

---

## Globally License-Exempt SRD / ISM Frequency Bands

This architecture uses Frequency-Modulated Continuous-Wave (FMCW) modulation and programmable TX power backoff so total Effective Isotropic Radiated Power (EIRP) remains within globally harmonized license-exempt Short-Range Device (SRD) and ISM allocations (ITU Radio Regulations, FCC Part 15/95, ETSI, ARIB, and MCMC Class Assignment):

| Band | License-Exempt Allocation | Regulatory Frameworks | Weather Radar Trade-Offs |
| :--- | :--- | :--- | :--- |
| **K-Band (24 GHz)** | `24.00 - 24.25 GHz` (250 MHz BW) | ITU ISM, FCC Part 15.249, ETSI EN 300 440, MCMC Class Assignment | Lowest rain attenuation (~3-8 dB/km) for deep convective core penetration. Strictest EIRP cap (+20 dBm in EU/MY; ~+33 dBm in US). |
| **V-Band (60 GHz)** | `57.00 - 64.00 GHz` (up to 71 GHz US) | FCC Part 15.255, ETSI EN 305 550, MCMC Class Assignment | Wide sweep bandwidth and high EIRP headroom (up to +40 dBm avg EIRP). Requires ZPHI phase attenuation correction in heavy rain. |
| **W-Band (77 GHz)** | `76.00 - 77.00 GHz` (76-81 GHz harmonized) | FCC Part 95, ETSI EN 302 264, ARIB, SRRC, MCMC Class Assignment | Highest Doppler velocity resolution for light drizzle and boundary-layer wind shear; compact feed footprint. |

---

## Repository Structure

```text
dualpol-fmcw-weather-radar/
|-- Cargo.toml                         # Rust 2024 edition manifest (rustfft, num-complex, static netcdf)
|-- LICENSE-SOFTWARE                   # Mozilla Public License 2.0 (MPL-2.0) for Rust, C++, and Python code
|-- LICENSE-HARDWARE                   # CERN Open Hardware Licence v2 Weakly Reciprocal (CERN-OHL-W-2.0)
|-- requirements.txt                   # Python dependencies (pyserial, numpy, matplotlib, arm-pyart, netCDF4)
|-- start_radar.sh                     # One-click Linux launcher with systemd & trap cleanup
|-- start_radar.bat                    # One-click Windows launcher with background worker cleanup
|-- README.md                          # Project documentation
|-- src/
|   `-- main.rs                        # Zero-copy UDP I/Q capture, 2D-FFT, ZPHI, dual-pol moments, NetCDF writer
|-- firmware/
|   |-- platformio.ini                 # PlatformIO configuration for ESP32-S3
|   `-- src/
|       `-- turret_firmware.cpp        # Stepper VCP/RHI scheduler, AS5600, A3144 Hall, BNO085, NEO-M9N
|-- config/
|   `-- weather_long_range.cfg         # 150 MHz meteorological chirp profile (10 m gates, 12 dB TX backoff)
|-- cad/
|   `-- mmwave_turret_assembly.scad    # Parametric OpenSCAD prime-focus dual-EVM spider & slewing base
|-- scripts/
|   |-- live_ppi_hud.py                # Real-time 4-panel Py-ART PPI/RHI display
|   |-- radar_boot_launcher.py         # Automated DCA1000EVM + TI UART boot & clean shutdown controller
|   `-- sweep_archiver.py              # Rolling .tar.gz NetCDF compressor and free-disk guard
`-- deploy/
    |-- mmwave-radar.service           # Linux systemd real-time FIFO service unit
    `-- install_windows_service.ps1    # Windows background service installer
```

---

## Exported Weather Radar Products (CF/Radial 1.4 NetCDF)

Every completed 360-degree PPI sweep or RHI slice is exported to `./sweeps/mobile_radar_sweep_XXXX.nc` with full georeferencing (`latitude`, `longitude`, `azimuth`, `elevation`, `range`) and the following variables:

| Variable | Units | Description |
| :--- | :--- | :--- |
| `DBZ` | `dBZ` | ZPHI attenuation-corrected radar reflectivity factor |
| `VEL` | `m/s` | Earth-relative radial Doppler velocity (chase vehicle velocity subtracted) |
| `WIDTH` | `m/s` | Doppler velocity spectrum width (turbulence and wind shear indicator) |
| `ZDR` | `dB` | Attenuation-corrected differential reflectivity (raindrop oblateness) |
| `PHIDP` | `degrees` | Differential propagation phase shift |
| `KDP` | `deg/km` | Specific differential phase (attenuation-immune rainfall rate estimator) |
| `RHOHV` | `1` (0-1) | Cross-polarization correlation coefficient (hail and non-meteorological echo filter) |
| `HID` | `0-5` | Fuzzy-logic hydrometeor classification (`0`=No Echo, `1`=Clutter, `2`=Drizzle, `3`=Moderate Rain, `4`=Heavy Downpour, `5`=Hail Mix) |

---

## Quick Start

### 1. Flash ESP32-S3 Turret Firmware
```bash
cd firmware
pio run --target upload
```

### 2. Build Release Rust 2024 DSP Engine
```bash
cargo build --release
```

### 3. Install Python Dependencies
```bash
pip install -r requirements.txt
```

### 4. Launch Full Radar Stack
* **Linux:**
  ```bash
  chmod +x start_radar.sh
  ./start_radar.sh /dev/ttyUSB0 config/weather_long_range.cfg
  ```
* **Windows:**
  ```cmd
  start_radar.bat COM4 config\weather_long_range.cfg
  ```

Press `Ctrl+C` (or close the HUD window) to trigger clean hardware shutdown (`sensorStop` to TI EVM and `CMD_STOP_RECORD` to DCA1000EVM).

---

## Dual Licensing

This project pairs weak-reciprocal licensing across both software and physical hardware so component-level improvements stay open while allowing integration into larger systems:

* **Software (`src/`, `firmware/`, `scripts/`, `config/`, `deploy/`):** Licensed under the **Mozilla Public License 2.0 ([MPL-2.0](LICENSE-SOFTWARE))**. Modifications to existing source files must remain open under MPL-2.0, while new modules or proprietary integrations can link alongside them.
* **Hardware & CAD (`cad/`):** Licensed under the **CERN Open Hardware Licence Version 2 - Weakly Reciprocal ([CERN-OHL-W-2.0](LICENSE-HARDWARE))**, the direct hardware counterpart to MPL-2.0. Modifications to the turret CAD and prime-focus dish mount sources must be shared openly under CERN-OHL-W-2.0, while larger assemblies integrating these parts can use other licenses.
