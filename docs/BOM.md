# Bill of Materials & Engineering Calculations — Banana Destroyer 3000

Full hardware breakdown extracted from Team Banana's 2nd-place technical report ([view on Canva](https://canva.link/z5jjr5mrj1cd1vu)).

## 1. Bill of Materials (BOM)

- **Total Parts:** 42 items (18 line items)
- **Electronics & Drivetrain Subtotal:** `3,352.50 EGP`
- **7075 Aluminum Chassis / Body:** `1,500.00 EGP` *(added here for completeness; omitted from the printed Canva report)*
- **True Total Build Cost:** **`4,852.50 EGP`**
- **Total Cost Savings:** `287.00 EGP` (sourced across Makers Electronics, 3D Smart, Ampere Electronics, HD Electronics, Lampatronics, and local suppliers)
- **Controller Note:** Originally designed around an ESP32 DIP-30 (listed in the BOM below), which burned out before competition—we swapped in an **Arduino Uno** for the actual competition build and won 1st Place.

| Component | Function | Qty | Unit (EGP) | Total (EGP) | Savings (EGP) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| 7075 Aluminum Chassis / Body | 30° wedge frame & armor fabrication *(added post-report)* | 1 | 1,500.00 | 1,500.00 | 0.00 |
| 25GA370 DC Gear Motor (12V, 250 RPM) | High-torque 4WD drivetrain | 4 | 250.00 | 1,000.00 | 0.00 |
| Robot Tires (65 mm High-Traction Rubber) | Arena traction & grip | 4 | 120.00 | 480.00 | 0.00 |
| ESP32 DIP-30 *(swapped to **Arduino Uno** for competition after ESP32 burnout)* | Main controller | 1 | 340.00 | 340.00 | 210.00 |
| Li-ion Battery Pack (12V 1500 mAh, 18650 + 20A BMS) | Primary high-current power supply | 1 | 320.00 | 320.00 | 0.00 |
| Brass Hex Couplings | Motor shaft-to-wheel coupling | 4 | 65.00 | 250.00 | 0.00 |
| Lithium Battery Charger Adapter (12.6V 2A) | Pack recharging & conditioning | 1 | 185.00 | 185.00 | 0.00 |
| 25GA370 Motor Mounting Brackets | Rigid motor chassis mounting | 4 | 40.00 | 160.00 | 0.00 |
| L298N Motor Driver Module | Dual H-bridge motor control | 2 | 70.00 | 140.00 | 40.00 |
| TCRT5000 IR Line Follower Sensor | Dohyo ring edge detection | 4 | 30.00 | 120.00 | 0.00 |
| HC-SR04 Ultrasonic Sensor Module | Opponent proximity detection | 3 | 40.00 | 120.00 | 15.00 |
| LM2596 DC-DC Buck Converter | 12V to 5V logic voltage regulation | 1 | 65.00 | 65.00 | 5.00 |
| HC-SR04 Sensor Mounting Brackets | Rigid sensor alignment | 3 | 20.00 | 60.00 | 0.00 |
| Copper Power Wire (1 mm / 18 AWG) | High-current power & ground lines | 3 | 17.50 | 52.50 | 0.00 |
| Jumper Wires (M-F, 20 cm, 10-Pin) | Signal & sensor wiring | 2 | 8.25 | 16.50 | 3.50 |
| Jumper Wires (F-F, 20 cm, 10-Pin) | Board-to-board signal routing | 2 | 8.25 | 16.50 | 3.50 |
| Micro USB Cable (30 cm) | Firmware upload & debugging | 1 | 15.00 | 15.00 | 10.00 |
| 3-Pin Master Rocker Switch (20 mm) | Main power cutoff / emergency switch | 1 | 12.00 | 12.00 | 0.00 |
| **Total** | **42 items (Full Build incl. 7075 Aluminum Body)** | **42** | — | **4,852.50** | **287.00** |

---

## 2. Power Budget & Battery Runtime

| Subsystem | Voltage | Avg Current | Max Current |
| :--- | :---: | :---: | :---: |
| 4× 25GA370 DC Gear Motors | 12 V | 0.25 A each | 1.2 A each |
| 2× L298N Motor Drivers | 12 V | 36 mA each | 2 A / channel |
| Main Microcontroller (Arduino Uno — competition build; originally ESP32) | 5 V (via LM2596) | ~80 mA | ~240 mA |
| 3× HC-SR04 Ultrasonic Sensors | 5 V | 15 mA each | 15 mA each |
| 4× TCRT5000 IR Sensors | 5 V | 15 mA each | 20 mA each |

**Runtime Estimation (12.6V 1.5 Ah pack, 20A BMS):**
- Assumed average system load `I_total = 2 A`, Depth of Discharge `DoD = 0.5`, efficiency `η = 0.8`:
- `t = (1.5 Ah × 0.5 × 0.8) / 2 A = 0.3 hours = 18 minutes` of safe continuous operation.

---

## 3. Drivetrain Torque Calculation

- Robot mass `M = 3 kg` (`0.75 kg` per wheel on 4WD), kinetic friction `μ_k ≈ 0.5`, tire radius `r = 3.25 cm` (65 mm wheel).
- Total required torque: `τ_total = μ_k × M × r = 0.5 × 3 × 3.25 = 4.875 kg·cm`
- Required torque per motor: `4.875 / 4 = 1.22 kg·cm`
- Selected motor (`25GA370`) stall torque: **`3.5 kg·cm`** (~2.9× safety margin).
