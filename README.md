# XIAO ESP32-S3 1S Brushed Mini-Drone FC

Two-layer flight-controller PCB for a 1S brushed mini-drone, designed for 1 oz copper. The back copper layer has a GND pour and a copper-pour keepout around the switch.

## Main components

- XIAO ESP32-S3 module on a 2x7 socket
- MPU-6050 on a 1x8 socket/header
- ME6211 3.3 V LDO (`U3`, BOM value `ME6211C33M5G-N`)
- Four `SI2300` MOSFETs and four `SS24-MS` Schottky diodes
- `JS202011SCQN` switch (`S1`) and `JP1` bypass jumper

## XIAO ESP32-S3 pinout

Pin names and board nets below are taken from the schematic's XIAO symbol, global labels, and no-connect markers.

| XIAO pin | Module pin | Board net |
| ---: | --- | --- |
| 1 | D0 / GPIO1 | `ADC_S` |
| 2 | D1 / GPIO2 | `PWM_M1` |
| 3 | D2 / GPIO3 | `PWM_M2` |
| 4 | D3 / GPIO4 | `INT_PIN` |
| 5 | D4 / GPIO5 | `I2C_SDA` |
| 6 | D5 / GPIO6 | `I2C_SCL` |
| 7 | D6 / GPIO43 | NC |
| 8 | D7 / GPIO44 | NC |
| 9 | D8 / GPIO7 | `PWM_M4` |
| 10 | D9 / GPIO8 | `PWM_M3` |
| 11 | D10 / GPIO9 | NC |
| 12 | 3V3 | `ESP_3.3V` |
| 13 | GND | GND |
| 14 | 5V | NC |

## Assembly

### Factory-populated SMD parts

The supplied BOM (`production/assembly/xiao_s3.csv`) lists 18 SMD parts, with blank DNP fields:

- C1-C2: two 10 uF capacitors
- D1-D4: four `SS24-MS` diodes
- Q1-Q4: four `SI2300` MOSFETs
- R1-R3 and R11-R14: seven 10 kOhm resistors
- U3: one `ME6211C33M5G-N` LDO

The placement file is `production/assembly/xiao_s3-all-pos.csv`.

### Hand-soldered / schematic DNP parts

The schematic marks these items DNP; populate only if intended for the build: U2 (XIAO ESP32-S3), S1 (`JS202011SCQN`), JP1, the MPU-6050 1x8 socket/header, BAT_SMALL1, motor connectors M1-M4, and C3 (220 uF).

**Part-data check:** the BOM's U3 value is `ME6211C33M5G-N`, while its datasheet field points to an AP2112 datasheet. Confirm the intended regulator datasheet before ordering.

## Repository map

```text
xiao_s3.kicad_pro / xiao_s3.kicad_sch / xiao_s3.kicad_pcb
sym-lib-table / fp-lib-table / .gitignore
lib/
  symbols/esp.kicad_sym
  footprints/espdrone.pretty/*.kicad_mod
  3dmodels/                         (no custom models referenced)
production/
  gerbers/                          Gerbers, drill files, and job file
  assembly/                         BOM and pick-and-place file
docs/xiao_s3.png
```

The PCB uses KiCad's stock 3D model variables for standard footprints. The original workspace contains no custom 3D model referenced by the board or the two custom footprints.
