# 2. Electronics and Wiring

> **WARNING — 230 V AC: Lethal voltage.** Mains wiring, circuit protections, and earthing/grounding must be performed and verified with power disconnected by a qualified person. Never work on live circuits. Check PE (Protective Earth) continuity before powering on.

> **Note:** This document covers hardware, jumpers, and physical wiring only. Software configuration (Klipper / firmware) is covered in the next guide.

---

## 1. Jumper Configuration (Complete Checklist)

All hardware jumpers must be verified before installing the drivers or powering on the system.

### Summary Table

| Board | Jumper / Header | Setting | Purpose |
|---|---|---|---|
| **BTT Octopus V1.1** | `USB Power` | **REMOVED** | Prevents powering the MCU via USB; forces 24 V `POWER` input. |
| **BTT Octopus V1.1** | `MOTOR0`–`MOTOR5` (Driver slots) | **1 jumper** on `UART / CS` | Enables UART mode for TMC2209 drivers (remove all SPI jumpers). |
| **BTT Octopus V1.1** | `DIAG0`, `DIAG1` | **INSTALLED** | Enables Sensorless Homing for CoreXY A (`MOTOR0`) and B (`MOTOR1`). |
| **BTT Octopus V1.1** | `DIAG2`–`DIAG5` | **REMOVED** | Prevents short-circuiting `STOP2`, `STOP4`, and `STOP5` endstop ports. |
| **BTT Octopus V1.1** | `FAN0`, `FAN6` (`VFAN`) | **24 V** | Supplies 24 V to the 5015 part-cooling fan and Volcano hotend fan. |
| **BTT Octopus V1.1** | `FAN7` (`VFAN`) | **5 V** | Outputs 5 V monitoring signal to the BTT Relay V1.2. |
| **BTT Octopus V1.1** | Used `STOP` ports | **5 V** | Powers the Optical Endstop and BTT SFS V2.0 at 5 V. |
| **BTT Relay V1.2** | `5V_DET` | **INSTALLED** | Enables 5 V detection + `PS_ON` auto-shutdown mode. |

---

### Detailed Configuration

#### 1.1 BTT Octopus V1.1 — MCU Power
- **`USB Power` jumper**: **REMOVED (open)**. The motherboard must be powered exclusively by the 24 V rail via the `POWER` terminal block, avoiding back-powering issues with the BTT Pi V1.2.

#### 1.2 BTT Octopus V1.1 — TMC2209 Drivers (UART Mode)
- Under each used driver slot (`MOTOR0` through `MOTOR5`), install **1 single jumper** on the **2nd row from the left**, bridging the `UART` / `CS` pins.
- **Remove all other jumpers** (SPI / Standalone configurations) under those slots.
- *Always double-check the silkscreen on the underside/top of your specific board revision before inserting the TMC2209 drivers.*

#### 1.3 BTT Octopus V1.1 — Sensorless Homing (`DIAG`)
- **`DIAG0` (`MOTOR0` — CoreXY A)** and **`DIAG1` (`MOTOR1` — CoreXY B)**: **INSTALLED** to enable Sensorless Homing on X and Y.
- **`DIAG2` (`MOTOR2_1` — Z1)**, **`DIAG3` (`MOTOR3` — Z2)**, **`DIAG4` (`MOTOR4` — Extruder)**, and **`DIAG5` (`MOTOR5` — Conveyor)**: **REMOVED**. Leaving these installed would short-circuit the corresponding `STOP` endstop ports (`STOP2`, `STOP4`, `STOP5`).

#### 1.4 BTT Octopus V1.1 — Fan Voltage (`VFAN`) & 5 V Monitoring
- **`FAN0`** (5015 part-cooling blower): jumper set to **`24V`**.
- **`FAN6`** (Volcano hotend heatbreak fan): jumper set to **`24V`**.
- **`FAN7`** (5 V monitoring link to BTT Relay V1.2): jumper set to **`5V`**.

#### 1.5 BTT Octopus V1.1 — Endstop Voltage (`STOP`)
- Install the **`5V` jumper** on the `STOP` ports used by the **Optical Endstop** (belt indexing) and the **BTT SFS V2.0** (filament sensor).

#### 1.6 BTT Relay V1.2 — 5 V Detection
- **`5V_DET` (Short-circuit / 5V detection)** jumper: **INSTALLED** to enable 5 V monitoring alongside the `PS_ON` signal. Verify the exact header silkscreen against your Relay board revision.

---

## 2. Global Wiring Diagram

> Click on the diagram to open and edit it in the Mermaid Live Editor.

[![Wiring & Power Architecture](https://mermaid.ink/img/pako:eNqNWN1u4kgWfpUjt5BodSXjKv-CdleywSyRIKDYZLQBtHLsInjj2Mg2nbDdLc3VaK579l32fh8lT7KqsjG2cZQkF4Gc7_vOr08VfBO82KdCX9iE8bO3dZMMJjerZBUBpPv7h8TdbcG2Bo61uFmuhKkbRCkQSYTblbDOYQADLC9XwgDLYMfeI83-cp_88jcsggGbfUrhC6TPQeZtKwxjsVwJ1hNNHmjkHcDO4h0nEbgegBdHmetlaQV_Y02MfyxXguk4cEND9wBf8SWphjA2bPvKZiHSzA1hlLhPtLTTyGcvGmkZk6vpciXM42eagL3f7cJDRXFusxiJDLfQimjXHDg3E1aLOMqSOKzKXRXhz4Nm7LOBMyuMMy-Ld_uUIfB7nsbGYjSylithTN2MJnmUFdnpzMasHjN7ZDkgs3Z8wrzK3Xvqf64jSRNJcuQ2zmhUAbfH4lgOC8SJ43BLXb_aF-PGWa4ETYRfgddy4CZZEvgPtAJyxmOeB_cFzpYmT0GaxdVkRoqIleVKYH9yoZEb5SHu2Mx6cRwG0UM1q9HYXK6E2zj03ChucLbUze4T6j5WCeaEhWpOnHhfG1Z7ZBftsUc2fCWX4jvlmE8Mx-IjbtJqMUxryMY-8mkCEvC2-WBSPx99ufZMOeMcbdLWirQ7ns4Wt6yRcRbEUbXBxnIlXFtTA7AGr7_9CUbVaDaMZtV4hxvWO1wzk6a5OtlTq2G1XrJk79fHdNDADOLoKz3Uuj-bs87MdlnguSFYkZ8eF0b3noYZBJFPX2rtr9Wn04G_sp98cUH3Pomfo8_QhzCIHlMQIYtBySE5ga2yi4uL7ythidcwWQnfwVicmcgarqsmY3G0SAWJr62mUS5oFSN_ebQrBXluL1qsasEurI0ELTfJtjC3oPuQUBr9cqBhGD-D76Zb6p8yVlnG2hsZa2uYW7UA5nYZvH40Fgu3rcjNlVm61Zlb3Kv6rUj31nD7JWf_778wn_1q3TBHbDueYbG4htvXP37C36-HH0DjmrRpDd8jkLr8BxhS6YJh2O49x8gn1bdBSlOInGPUM6EWkFYTml-dI_S6TBuk3pThAK6as1tBk0ZXzuGNUSlOnOK0LOeE8CeSSNVBYVUv_eA1b8kX6LLIPteLWUOSHMmC6ua3EH70vYmX1jC2xKYyaUHKObJVmbyd62yf7fZZespV5rnWHkYWW-lHWcNs4cCpk6Y1bIGpOez1j59NDCkxWlOKnc4tOL2mdQQ18lHgFqZxFGRxEkQPp3z4Q056b_aut4aRca3BF6bQmKUqUBILYBHGWzNkZ27ku4kPWzeJaJrSFLrZNvAeWUA0BS8O44T6cH-AzT7y2Ml4WoQSnzRZrkbb6RRXTK8Yy26cuNEDPbJAEluixWuY2xeza_Dc-5A28up0YGGbMHQzF7r34b6iddwAV6USWXOwAa-__4TBSe-0dzqdypUghe4uiB4rORGWkyS1BCmtwRmLJ0l28WqByWtwzCqqHKdOB2wapdyrd3CrlZQRSBoCSYfX3_7DblopdPPjpwJSeGhqi09lDcrFc5BQKC5gJ__mxGkhqHw8KsnwK2ILUONANQeytcS32b_2Tzt2D_nO7oktLH3Nb3slyXZmcwgi9uwykj2yW0i9NaS8PCfeJqGUk3kL586pjhnd7WgCT3HeRN9NHoGf2pV69fLxPHcli2vgl6bS0XTmzG5EvoCMFjxuxWOOb8lfJq148s-ccdeyO2WplSLlhJYVKsutBJkTWuZSVlrxCscPWlfDIaRp9dlmZeX_BRFhRJCEZKRAmiXxI-1_0k1ZwRLK3148B3627Uu7lyZVRVpJ6RmDoUTOKMd_sIuXmyTuoa-C3NTRERYRJgjLCKsI64iIiBBEZETU0oGFRVEU342phzBGWEJYQVhDuIcIRkRCREFEQ6RXyonih-SIfiqKQUyLvMuQxJIxGumDpg-lgYFLBlZUZfABBkGSVJKGOjbVD5BkJGlI0islMAYD_D5PQdKpDaOeoRPlfVIPySKSMZIJkiUky6UAsbSzQSkEchEvdNN0SDeQUi-j-wQ2QRj2P20Uqvouqo9og-FlSVjAqbQhGx9VC-uJDfhuH6TpUd6nhJIS76lEJ3oTT5Ngtz0SMPstCYqiVNDsYwQyFogffaj4iHBMqIqb2wvEri-I3zt4QFUze-rR_IonVpM3bhzEDi3Elz0ajU1kThxkj2xkWkPETyo0NdDURNM7jKZ3BE0tNB2g2dwp8hCQ8JAEvtDPkj1FwhNNnlz2VvjG_KyEbEvZN0d9WAkJ9fcvF_wCsRJW0Q8BCTs3uovjpyM7ifcPW6G_ccOUImG_892MDgP3IXFPEMo-7w_ifZQJfSLphIsI_W_Ci9C_wJhcKpoo61pPU0VNJgQJB6Evq9IlkUQRiz1dlYiOfyDh39wvvsQEq6KKcU_TJK2nyEigPruFTfPv8fjXeT_-D6bA_8M?type=png)](https://mermaid.live/edit#pako:eNqNWN1u4kgWfpUjt5BodSXjKtvYoN2VbDBLJAgIm4w2gFaOXYA3jo1s0wnb3dJcjea6Z99l7_dR8iSrKhtjG0dJchHI-b7v_PpUwTfBjTwq9IRNED27OydOYTxfxasQIDk8bGNnvwPL7NvmYr5cCRPHDxMgkgh3K2GdwQD6WF6uhD6WwYrcR5r-5SH-5W9YBB02h4TCF0ie_dTdlRj6YrkSzCcab2noHsFKoz0nEbjtgxuFqeOmSQk_N8f6P5YrwbBtmNPAOcJXfE3KIYx0y7qxWIg0dQIYxs4TLew09NiLWlr6-GayXAmz6JnGYB32--BYUpxZLEYiwx00Ipo1-_Z8zGoRhWkcBWW5mzz8mV-Pfdq3p7lx6qbR_pAwBH7P00hfDIfmciWMqJPSOIuyJDuZWpjVY2oNTRtk1o5PmFe5_UC9z1UkqSNJhtxFKQ1L4OZYbNNmgdhRFOyo45X7os_t5UpQRfgVeC37TpzGvrelJZA9GvE8uC-wdzR-8pM0KiczVESsLFcC-5MJDZ0wC3HPZtaNosAPt-WshiNjuRLuosB1wqjG2VEnfYip81gmGGMWqjG2o0NlWK2hlbfHGlrwlVyL75RjNtZtk4-4QcvFMMwBG_vQozFIwNvmgUG9bPTlyjNljzK0QRsr0ux4Ml3csUZGqR-F5Qbry5Vwa050wCq8_vYn6GWjUTMaZeM9rlnvccVM6ubyZE_MmtV8SeODVx3Tfg3Tj8Kv9Fjp_nTGOjPdp77rBGCGXnJaGO0HGqTghx59qbS_Up9WC_7KfrLFBe2HOHoOP0MPAj98TECENAIlg2QEtsqurq6-r4QlXsN4JXwHfXFhImu4LZv0xcki5SS-tupGOaeVjPzlya7k5Jm1aLB2cnZurSVoOnG6g5kJ7W1MafjLkQZB9Ayek-yod864wzJW38hYXcPMrAQws4rgtZMxX7hNRa6vzMKtxtzibtlvSbq7hrsvGft__4XZ9Fdzzhyx7XiBxeIa7l7_-Al_vx18AI0r0oY5eI9AqvIfYEiFC4Zhu_cSI59V3wYpdSFyielcCDWA1IrQ7OYSoVVlmiDVpgz6cFOf3RKa1LpyCa-NSn7i5KdlMSeEP5FEKg8Kq3rhB695S75Am0X2uVrMCpJkSBZUO7uF8KPvTby0hpEp1pVJA1LOkI3K5O1cp4d0f0iTc64yz7XyMLLYCj_KGqYLG86dNMxBA6yTwV7_-FnHkAKj1qXY6dyA0ypaJ1AtHwXuYBKFfhrFfrg958MfctJ9s3fdNQz1WxW-MIXaLJWBkpgD8zDemiErdULPiT3YOXFIk4Qm0E53vvvIAqIJuFEQxdSDhyNsDqHLTsbzIpT4pMlyOdpWK79iuvlYtqPYCbf0xAJJbIgWr2FmXU1vwXUeAlrLq9WChWXAwEkdaD8Eh5LWaQPcFEpkzcE6vP7-E_pnvfPeabVKV4IE2ns_fCzlRFhOktQQpLQGeySeJdnFqwEmr8E2yqhinFotsGiYcK_u0SlXUkYgqQgkDV5_-w-7aSXQzo6fEkjhoXUafCprUK6e_ZhCfgE7-zfGdgOhw8ejlAy_IjYAVQ7sZEC2lvg2-9fhac_uId_ZPbGBpa35ba8gWfZ0Bn7Inl1GsoZWA6m7hoSX58zbxJRyMm_hzD7XMaX7PY3hKcqa6DnxI_BTu1Svbjael65kcQ380lQ4mkzt6VzkC0hvwONGPOb4hvxl0ogn_8wY9w27U5YaKVJGaFihstxIkDmhYS5lpRGvcHy_cTUcA5qUn21WVv5fEBFGBElIRgokaRw90t4nzZAVLKHs7dWz76W7nrR_qVM7SC0oXb0_kMgF5fQPdvFy4tg59jog13U0hEWECcIywh2ENURERAgiMiKdwoGJRVEU342pizBGWEJYQVhFuIsIRkRCREFERaRbyInih-SIdi6KTgyTvMuQxIIxHGr9ug-lgYELBlY6Sv8DDIIkqSANNGx0PkCSkaQiSSuVQO_38fs8BUnnNgy7ukaU90ldJItIxkgmSJaQLBcCxFQvBiUXyETcwEmSAd1AQt2UHmLY-EHQ-7RRaMdzUHVEaww3jYMcTqUN2XioXFhXrMH3Bz9JTvIeJZQUeLdDNKLV8TT297sTAbPfgqAoSgnNPkYgfYH40YfyjwinhMq4mbVA7PqC-L2DB1Q2s6cezW54YhV5fW4jdmghvuzRcGQgY2wja2ghwxwgflKhiY4mBprcYzS5J2hiokkfTWd2noeAhG3se0IvjQ8UCU80fnLYW-Eb87MS0h1l3xz1YCXE1Du8XPELxEpYhT8EJOyd8D6Knk7sODpsd0Jv4wQJRcJh7zkpHfjONnbOEMo-7_ejQ5gKPSKpXS4i9L4JL0LvCnc610TSiKTIqtSRiIaEo9CTuvhaUlVZxrLYIcoPJPybO8XXMsaq1JU03O2qGlYVJFCPXcEm2Zd4_Lu8H_8Hugj_RA)

---

## 3. Hardware Pinout & Wiring Details

### Table 1 — Power Distribution (230 V AC Mains & 24 V DC)

| Connection | Type / Suggested Color | Origin (Terminal) | Destination (Terminal) | Details / Notes |
|---|---|---|---|---|
| **Mains Input (L / N)** | 230 V AC (Brown / Blue) | C14 Inlet (10 A fused + switch) | Emergency Stop (2× NC contacts) | Breaks both Live and Neutral. |
| **Mains to Relay** | 230 V AC (Brown / Blue) | Emergency Stop (Output) | BTT Relay V1.2 (`AC IN`) | — |
| **Relay to PSU** | 230 V AC (Brown / Blue) | BTT Relay V1.2 (`AC OUT`) | 24 V PSU (`L` / `N`) | — |
| **Protective Earth (PE)** | Green / Yellow | C14 Inlet (`PE`) | Metal Chassis & PSU (`PE / GND`) | Mandatory continuity check. |
| **Octopus Power** | 24 V DC (Red / Black) | 24 V PSU (`+V` / `-V`) | Octopus (`POWER` + / -) | `USB Power` jumper removed. |
| **BTT Pi Power** | 24 V DC (Red / Black) | 24 V PSU (`+V` / `-V`) | BTT Pi V1.2 (`24V IN`) | Powered directly from the 24 V PSU. |
| **Bed MOSFET Power** | 24 V DC (Heavy gauge) | 24 V PSU (`+V` / `-V`) | Bed 40 A MOSFET (`DC IN`) | Use 14–16 AWG wire for power. |
| **Hotend MOSFET Power** | 24 V DC (Heavy gauge) | 24 V PSU (`+V` / `-V`) | Hotend 40 A MOSFET (`DC IN`) | Use 14–16 AWG wire for power. |

### Table 2 — Heaters (External MOSFETs) and Thermistors

| Connection | Type / Suggested Color | Origin (Terminal) | Destination (Terminal) | Details / Notes |
|---|---|---|---|---|
| **Bed MOSFET Control** | 24 V Signal (Red / Black) | Octopus (`BED_OUT` + / -) | Bed MOSFET (`CONTROL / SIGNAL`) | The Octopus only drives the MOSFET control signal. |
| **Bed Power** | 24 V DC (Heavy gauge) | Bed MOSFET (`HOTBED / OUT`) | Ender 3 Heated Bed | — |
| **Hotend MOSFET Control** | 24 V Signal (Red / Black) | Octopus (`HE0` + / -) | Hotend MOSFET (`CONTROL / SIGNAL`) | — |
| **Hotend Power** | 24 V DC (Heavy gauge) | Hotend MOSFET (`OUT`) | 70 W 24 V Heater Cartridge | — |
| **Bed Thermistor** | Analog signal | Ender 3 Bed | Octopus (`TB` / `THB`) | Non-polarized (2 wires). |
| **Hotend Thermistor** | Analog signal | Volcano Heater Block | Octopus (`TH0`) | Non-polarized (2 wires). |

### Table 3 — Stepper Motors (NEMA 17 — TMC2209 UART)

| Octopus Port | Axis / Function | Driver & `DIAG` Jumper | Details |
|---|---|---|---|
| `MOTOR0` | Motor A (CoreXY) | `DIAG0` **Installed** | Sensorless Homing X |
| `MOTOR1` | Motor B (CoreXY) | `DIAG1` **Installed** | Sensorless Homing Y |
| `MOTOR2_1` | Z1 Axis | `DIAG2` **Removed** | — |
| `MOTOR3` | Z2 Axis | `DIAG3` **Removed** | — |
| `MOTOR4` | Extruder | `DIAG4` **Removed** | — |
| `MOTOR5` | Conveyor | `DIAG5` **Removed** | — |

### Table 4 — Sensors, Fans, and Logic

| Peripheral | Type / Voltage | Octopus Port | Details / Pinout |
|---|---|---|---|
| **BLTouch** | 5 V / Signal | `BLTouch` port (`PB6` / `PB7`) | 5 wires: `GND`, `5V`, `Servo (PB6)`, `GND`, `Probe (PB7)`. |
| **Optical Endstop** | 5 V (`5V` jumper on `STOP`) | Free `STOP` port (e.g., `STOP2`) | Do not install the corresponding `DIAG` jumper. |
| **BTT SFS V2.0** | 5 V (`5V` jumper on `STOP`) | `STOP` ports (e.g., `STOP4` & `STOP5`) | 2 signals: Encoder (motion) + Switch (runout). |
| **Part Cooling Fan (5015)** | 24 V (`VFAN` on `24V`) | `FAN0` | — |
| **Heatbreak Fan** | 24 V (`VFAN` on `24V`) | `FAN6` | Always on (or controlled depending on config). |
| **Relay 5 V Monitoring** | 5 V (`VFAN` on `5V`) | `FAN7` | Connected to the 5 V detection input on the BTT Relay V1.2. |
| **PS_ON Signal** | Logic signal | `PS_ON` (Octopus) | Connected to the `PS_ON` pin on the BTT Relay V1.2. |
| **Pi ↔ Motherboard Link** | Data (USB) | `USB-C` port (Octopus) | Connected to a `USB-A` port on the BTT Pi V1.2. |
