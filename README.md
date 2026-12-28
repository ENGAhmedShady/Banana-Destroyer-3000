# 🤖 Banana Destroyer 3000 — 3kg Autonomous Sumo Robot

> 🥇 **1st Place** — *EndGame Sumo Robot Competition* *(Team Banana)*

[![Category](https://img.shields.io/badge/Category-3kg%20Autonomous%20Sumo-0EA5E9?style=for-the-badge)](#specifications)
[![Result](https://img.shields.io/badge/Result-1st%20Place-F59E0B?style=for-the-badge)](#competition-result)
[![Chassis](https://img.shields.io/badge/Chassis-7075%20Aluminum-1E293B?style=for-the-badge)](#specifications)
[![Controller](https://img.shields.io/badge/Controller-Arduino%20Uno-00979D?style=for-the-badge&logo=arduino&logoColor=white)](#specifications)
[![License: MIT](https://img.shields.io/badge/License-MIT-22C55E?style=for-the-badge)](./LICENSE)

---

## Overview

**Banana Destroyer 3000** is a **3 kg autonomous Sumo Robot** engineered by **Team Banana** (Zagazig University) for the **EndGame Sumo Robot Competition**. Built around a rigid **7075 Aluminum 30° wedge chassis** modeled in SolidWorks, a high-torque 4WD drivetrain, multi-directional ultrasonic opponent tracking, and fail-safe IR boundary avoidance, the robot won **1st Place**.

📄 **[Read the Full 18-Page Technical Report on Canva →](https://canva.link/z5jjr5mrj1cd1vu)**  
🎬 **[Watch the Robot Demo Video →](./assets/robot-demo.mp4)** *(raw MP4 in `assets/robot-demo.mp4`)*

---

## Gallery — CAD, Wiring & Competition Win

| 3D Isometric CAD (SolidWorks) | 3D Side CAD — Drivetrain & Wedge |
| :---: | :---: |
| <img src="./assets/cad-isometric.jpg" alt="Banana Destroyer 3000 Isometric CAD" width="100%" /> | <img src="./assets/cad-side.png" alt="Banana Destroyer 3000 Side CAD" width="100%" /> |

| Internal Electrical Wiring & Power Bus | Team Banana with the Built Robot |
| :---: | :---: |
| <img src="./assets/wiring-internal.jpg" alt="Internal Electrical Wiring" width="100%" /> | <img src="./assets/team-banana.jpg" alt="Team Banana holding Banana Destroyer 3000" width="100%" /> |

### Competition Result
<p align="center">
  <img src="./assets/first-place-win.jpg" alt="Team Banana — 1st Place Winner (557.55 pts) at EndGame" width="90%" />
</p>

---

## Specifications

| Parameter | Specification |
| :--- | :--- |
| **Weight Class** | 3 kg Autonomous Sumo |
| **Footprint / Height** | ~198 × 200 × 140 mm *(within 200 × 200 mm limit)* |
| **Chassis Material** | 7075 Aluminum (SolidWorks CAD, 30° front scoop wedge — `1,500 EGP`) |
| **Controller** | **Arduino Uno** *(switched in for competition after the original ESP32 DIP-30 burned out)* |
| **Drivetrain** | 4× `25GA370` 12V 250 RPM DC Metal-Gear Motors (3.5 kg·cm stall torque) + 4× 65 mm high-traction rubber tires & brass hex couplings |
| **Motor Drivers** | 2× `L298N` Dual H-Bridge Motor Driver Modules |
| **Opponent Detection** | 3× `HC-SR04` Ultrasonic Sensors (Front, Left, Right — 50 cm search range, 20 cm full-speed attack boost) |
| **Edge Detection** | 4× `TCRT5000` IR Line Sensors (highest-priority ring boundary avoidance) |
| **Power & Protection** | 12.6V `1500 mAh` 18650 Li-ion Pack + `20A BMS` + 20 mm Master Rocker Switch + `LM2596` 12V→5V Buck Converter (~18 min runtime) |
| **Total Build Cost** | **4,852.50 EGP** (`3,352.50 EGP` electronics & drivetrain + `1,500.00 EGP` aluminum body; `287.00 EGP` saved — see [`docs/BOM.md`](./docs/BOM.md)) |

> **Field Engineering Note:** Although the initial report and BOM were designed around an ESP32 DIP-30, the ESP32 burned out prior to competition. Team Banana rapidly migrated the wiring and control logic to an **Arduino Uno** (visible in the internal wiring photo above) and went on to win **1st Place**.

---

## Autonomous Strategy Flowchart

The control logic enforces strict safety priority: **1. Edge Avoidance → 2. Attack Opponent → 3. Tornado Search**.

```mermaid
flowchart TD
    A["START — Init Pins, Stop Motors, 3s Delay"] --> B["Read 4x TCRT5000 IR Sensors"]
    B --> C{"Ring Edge Detected?"}
    C -- "YES (Highest Priority)" --> D["Avoid Edge: Escape + Turn Away"]
    D --> B
    C -- "NO" --> E["Read 3x HC-SR04 Ultrasonic Sensors"]
    E --> F{"Opponent <= 50 cm?"}
    F -- "YES" --> G{"Distance <= 20 cm?"}
    G -- "YES" --> H["Full-Speed Attack Charge"]
    G -- "NO" --> I["Align & Drive Toward Opponent (Front / Left / Right)"]
    H --> B
    I --> B
    F -- "NO" --> J["Tornado Search: Rotate & Reverse Direction Every 2s"]
    J --> B
```

---

## Engineering Calculations Summary

- **Motor Torque Check:** For a 3 kg robot (`μ_k ≈ 0.5`, 65 mm wheel radius `r = 3.25 cm`), total required torque is `4.875 kg·cm`, or **`1.22 kg·cm` per motor** across 4WD — comfortably within the `25GA370`'s **`3.5 kg·cm`** stall torque.
- **Battery Runtime:** Using a 12.6V `1.5 Ah` Li-ion pack (`DoD = 0.5`, `η = 0.8`, `I_total ≈ 2 A`), safe continuous operating time is **`18 minutes`**.

Full component pricing, power budget, and calculations are documented in **[`docs/BOM.md`](./docs/BOM.md)**.

---

## Team Banana

| Member | Primary Role & Contributions |
| :--- | :--- |
| **[Ahmed Shady](https://github.com/ENGAhmedShady)** | **Team Leader** — Project scheduling, BOM & budget optimization, electrical wiring & integration, technical report formatting & final QA |
| **Omar Wael** | **Embedded Systems** — Sensor interfacing, edge-avoidance & fail-safe routines, firmware debugging & brownout prevention |
| **Abd El-Rahman** | **Mechanical Design** — SolidWorks CAD, dimensional & weight compliance, sensor mounting & chassis rigidity |
| **Mahmoud Elbaz** | **Power Management** — Autonomous attack/movement strategy, safety considerations & power system planning |
