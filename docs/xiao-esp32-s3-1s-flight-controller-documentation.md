# XIAO ESP32-S3 1S Brushed Mini-Drone Flight Controller

## 1. Project Overview

A compact, 2-layer flight controller PCB designed for 1S LiPo brushed mini-drones. The board is built around the Seeed Studio XIAO ESP32-S3 and an MPU-6050 IMU, with a 4-channel low-side MOSFET motor driver stage and a dedicated $3.3\,\text{V}$ LDO regulator.

---

## 2. Component List (BOM) & Sourcing

### Factory-Assembled Components (SMT)

| Reference | Component / Value | Qty | Package | Role | Robu.in Link (SKU) |
| :--- | :--- | :---: | :--- | :--- | :--- |
| **U3** | ME6211C33M5G-N ($3.3\,\text{V}$ LDO)\* | 1 | SOT-23-5 | $3.3\,\text{V}$ logic power regulation | [MIC5219-3.3YM5-MS (Drop-in alt)](https://robu.in/product/mic5219-3-3ym5-ms-msksemi-fixed-3-3v-24v-sot-23-5-voltage-regulators-linear-low-drop-out-ldo-regulators-rohs/) (`R242013`) |
| **Q1–Q4** | SI2300 (N-Channel MOSFET) | 4 | SOT-23 | Low-side brushed motor drivers | [SI2300-HXY 20V 6A SOT-23](https://robu.in/product/si2300-hxy-mosfet-20v-6a-350mw-27m%25cf%25894-5v-500mv-1-n-channel-sot-23-mosfets-rohs/) (`R248300`) |
| **D1–D4** | SS24-MS (Schottky Diode) | 4 | SMA | Motor flyback protection | [SS24-JSCJ 40V 2A SMAG](https://robu.in/product/ss24-jscj-40v-independent-type-550mv2a-2a-smag-schottky-diodes-rohs/) (`R221247`) |
| **C1, C2** | $10\,\mu\text{F}$ Ceramic Capacitor | 2 | SMD (0805 / 1206) | LDO input/output decoupling | [10uF 25V 0805](https://robu.in/product/10uf-10000nf-25-v-capacitor-0805-smd-package-pack-of-10/) (`1089854`) / [10uF 16V 1206](https://robu.in/product/31cr71c106ka64l-murata-cap-smd-mlcc-10-f-16-v-1206-pack-of-1/) (`1532353`) |
| **R1–R3, R11–R14** | $10\,\text{k}\Omega$ Resistor | 7 | SMD (0805 / 1206) | Gate pull-downs & ADC voltage divider | [Yageo 10K 0805](https://robu.in/product/rc0805fr-0710kl-yageo-res-thick-film-0805-10k-ohm-1-0-125w1-8w-%25c2%25b1100ppm-c-pad-smd-t-r/) (`R135875`) / [10K 1206](https://robu.in/product/10k-ohm-1-4w-1206-resistorreel-of-5000/) (`662903`) |

*\*Note on **U3**: For factory PCBA (JLCPCB/LCSC), use exact part `ME6211C33M5G-N` (LCSC: `C82942`). For local hand-soldering from Robu, `MIC5219-3.3YM5-MS` is a pin-compatible SOT-23-5 $3.3\,\text{V}$ $500\,\text{mA}$ drop-in replacement. If the $10\,\text{k}\Omega$ resistors are marked DNP, only the 11 parts (`U3`, `Q1–Q4`, `D1–D4`, `C1–C2`) are factory-populated.*

### Hand-Soldered / User-Populated Components (DNP)

| Reference | Component / Value | Qty | Role | Robu.in Link (SKU) |
| :--- | :--- | :---: | :--- | :--- |
| **U2** | Seeed Studio XIAO ESP32-S3 | 1 | Main MCU module | [XIAO ESP32S3](https://robu.in/product/seeed-studio-xiao-esp32s3-2-4ghz-wifi-ble-5-0/) (`1569230`) |
| **MPU-6050** | MPU-6050 3-Axis IMU (GY-521) | 1 | 6-axis IMU sensor | [MPU-6050 Gyro & Accel](https://robu.in/product/mpu-6050-gyro-sensor-2-accelerometer/) (`2846`) |
| **S1** | JS202011SCQN (DPDT Slide Switch) | 1 | Main battery power switch | [C&K JS202011SCQN SMD](https://robu.in/product/js202011scqn-ck-300ma-standing-paste-dpdt-6v-5-thousand-times-smd-slide-switches-rohs/) (`R185129`) |
| **C3** | $220\,\mu\text{F}$ Electrolytic Cap (THT) | 1 | Bulk 1S battery power filtering | [Rubycon 220uF 25V D8×L9mm](https://robu.in/product/25ml220mefc8x9-rubycon-220uf-25v-%25c2%25b120-190ma120hz-plugind8xl9mm-aluminum-electrolytic-capacitors-leaded-rohs/) |
| **Sockets** | $2.54\,\text{mm}$ Female Header Strip | 1 | Cut to 2×7 (XIAO) & 1×8 (MPU-6050) | [2.54mm 1x40 Female Header](https://robu.in/product/2-54mm-1x40-pin-female-single-row-header-strip-pack-of-10/) (`555698`) |
| **JP1** | 2-Pin Solder Jumper (Open) | 1 | Optional switch bypass | PCB footprint only |
| **BAT_SMALL1** | 2-Pin Battery Connector | 1 | 1S LiPo input (`BAT_L`) | Direct solder or JST-PH 2.0 |
| **M1–M4** | 2-Pin Motor Pads / Connectors | 4 | Brushed motor outputs | Direct solder or Micro JST 1.25 |

---

## 3. Engineering & PCB Design Specifications

### Stackup & Copper

* **Layers:** 2-Layer PCB (`F.Cu` and `B.Cu`)
* **Copper Weight:** $1\,\text{oz}$
* **Surface Finish:** HASL (Leaded)
* **Solder Mask:** Green

### Design Rules & Routing

* **Minimum Clearance:** $0.25\,\text{mm}$
* **Main Power Traces (`BAT_L`, Motor Power):** $1.5\,\text{mm}$ – $2.0\,\text{mm}$
* **Signal Traces (I2C, PWM, INT, ADC):** $0.3\,\text{mm}$
* **Vias:** $0.6\,\text{mm}$ outer diameter / $0.3\,\text{mm}$ drill hole (minimum $0.15\,\text{mm}$ annular ring)

### Grounding & Isolation

* **Ground Plane:** Solid `GND` copper pour on `B.Cu` with stitching vias near `Q1–Q4` for low-impedance motor return paths.
* **Keepout Zone:** Zone-fill keepout placed on `B.Cu` around the `S1` power switch / `JP1` area to maintain clearance around switch pads and high-current paths.

### Power Architecture

* **Input:** 1S LiPo battery (`BAT_L`) routed through `S1` (with `JP1` bypass option) and buffered by `C3` ($220\,\mu\text{F}$).
* **Logic Rail:** `ME6211` (`U3`) steps 1S battery voltage down to a clean $3.3\,\text{V}$ rail for the XIAO ESP32-S3 and MPU-6050.
* **Motor Stage:** Four `SI2300` MOSFETs (`Q1–Q4`) driven by PWM signals from the XIAO, each paired with an `SS24-MS` flyback diode (`D1–D4`) across the motor terminals.

---

## 4. Key Pinout Summary

| Function | XIAO ESP32-S3 Pin | Notes |
| :--- | :--- | :--- |
| **Battery ADC Sense** | D0 / GPIO1 | Connected via resistor divider (`ADC_S`) |
| **Motor 1 PWM** | D1 / GPIO2 | Drives `Q1` |
| **Motor 2 PWM** | D2 / GPIO3 | Drives `Q2` |
| **MPU-6050 Interrupt** | D3 / GPIO4 | IMU `INT_PIN` |
| **I2C SDA** | D4 / GPIO5 | Connected to MPU-6050 SDA |
| **I2C SCL** | D5 / GPIO6 | Connected to MPU-6050 SCL |
| **Motor 3 PWM** | D9 / GPIO8 | Drives `Q3` |
| **Motor 4 PWM** | D10 / GPIO9 | Drives `Q4` |

---

## 5. Fabrication & Assembly Notes

* **Manufacturing Files:** Exported in Gerber X2 format (Protel extensions) with Excellon `.drl` drill files (`PTH` and `NPTH`).
* **PCBA Files:** `xiao_s3.csv` (BOM) and `xiao_s3-all-pos.csv` (CPL / Pick-and-Place).
* **Pre-Order Verification:** Before confirming factory assembly, verify the 3D/2D placement preview for `D1–D4` cathode stripe orientation, `Q1–Q4` SOT-23 pinout, and `U3` SOT-23-5 pin 1 alignment.
* **Hand-Soldering Order (After Receiving Boards):** Solder `S1` (and $10\,\text{k}\Omega$ resistors if DNP) first, followed by the XIAO 2×7 female sockets, MPU-6050 header, `C3` electrolytic capacitor, battery connector, and motor leads.