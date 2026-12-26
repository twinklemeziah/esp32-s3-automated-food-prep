# ESP32-S3 Automated Food Preparation System

![Status](https://img.shields.io/badge/status-documentation%20%2F%20in%20development-blue)
![MCU](https://img.shields.io/badge/controller-ESP32--S3%20%2B%20Arduino-green)
![Interface](https://img.shields.io/badge/comms-UART-orange)

A dual-controller embedded automation system designed to execute repeatable food-preparation and recipe-specific sequences including ingredient handling, chopping, grinding, liquid dispensing, cleaning, and controlled heating.

---

## System Architecture

```mermaid
flowchart LR
    HMI["7-inch HMI"] <--> ESP["ESP32-S3 (Primary Controller)"]
    ESP <-->|"UART (use 5V→3.3V level shifting + common GND)"| ARD["Arduino (Secondary Controller)"]
    ESP --> TB["TB6600 Drivers / NEMA 17 Steppers"]
    ESP --> PCA["PCA9685 PWM Expansion"]
    ESP --> BTS["BTS7960 High-Current DC Driver"]
    ESP --> REL["4-Ch Relay Module (Oil, Water, Hot Water, Soap)"]
    HX["HX711 + 5 kg Load Cell"] --> ESP
    TOF["VL53L0X / VL53L1X ToF Sensor"] --> ESP
    ARD --> HEAT["Heating Control Subsystem"]
```

## Components *(Planned / Evolving — confirm installed vs. proposed)*

| Component | Role |
| :--- | :--- |
| ESP32-S3 | Main embedded controller, HMI & sequence orchestration |
| Arduino | Secondary control unit for auxiliary commands |
| 7-inch HMI | User interaction & recipe/serving selection |
| TB6600 | Stepper motor drivers |
| NEMA 17 steppers | Position-controlled mechanisms |
| PCA9685 | Multi-channel PWM expansion |
| BTS7960 | High-current DC motor driver |
| 4-channel relay module | Oil, normal water, hot water, soap water (~5 s timed intervals) |
| HX711 + 5 kg load cell | Ingredient weight measurement (target 0–1 kg, ±10 g accuracy) |
| VL53L0X / VL53L1X | Optical ToF cartridge-level sensing |

## Earlier Firmware Configuration *(Verify Against Final Wiring)*

| Mechanism | STEP Pin | DIR Pin | Frequency | Notes |
| :--- | :--- | :--- | :--- | :--- |
| Carousel | GPIO 4 | GPIO 39 | 200 Hz | ~533 steps/sector |
| Spice actuator | GPIO 5 | GPIO 40 | 1500 Hz | 30,000 steps, ~1 s hold |

### Independent Controls & Bugs Addressed
- Independent speed control for mechanisms (onion up/down, tomato up/down, chopper up/down, grinder up/down, carousel, spice dispensing).
- Resolved logical bugs where **chopper downward travel ran significantly longer than upward**, and **grinder up/down commands were interchanged**.

## Requested Serving 1 Recipe Sequence (17 Steps)

| Step | Operation | Step | Operation |
| :---: | :--- | :---: | :--- |
| 1 | Onion up 1 | 10 | Chopper up |
| 2 | Chopper down | 11 | Normal water |
| 3 | Chopper up | 12 | Motor ON (10 s) |
| 4 | Motor ON (5 s) | 13 | Motor OFF (5 s) |
| 5 | Motor OFF | 14 | Motor ON (10 s) |
| 6 | Grinder up | 15 | Motor OFF |
| 7 | Grinder down | 16 | Grinder up |
| 8 | Tomato up 1 | 17 | Hot water |
| 9 | Chopper down | | |

## Heating Subsystem Safety Note

The heating concept involves an ESP32-controlled power board intended for up to **1800 W** using a **Philips induction coil**. This high-power mains subsystem must be isolated from low-voltage motor control with appropriate switching devices, thermal/overcurrent protection, enclosure insulation, and an independent emergency stop. *Do not treat as fully operational until verified and documented.*

## Repository Structure

```text
esp32-s3-automated-food-prep/
├── firmware/
│   ├── esp32-s3/   # Primary controller code & HMI logic
│   └── arduino/    # Secondary UART command handler
├── hardware/       # Wiring diagrams, schematics, BOM
├── mechanical/     # CAD drawings, step counts, cartridge geometry
├── docs/           # Interview prep & pending documentation
├── LICENSE
└── README.md
```

## Pending Details to Add

- [ ] Final confirmed GPIO pinout table
- [ ] Final motor count and actuator specs
- [ ] Verified UART command protocol (`HEAT`, `STATUS`, error handling, E-stop)
- [ ] Mechanical drawings & ToF cartridge calibration data
- [ ] Load-cell HX711 calibration factor and accuracy test results
- [ ] Final heating power-stage schematic and safety validation

## License

Released under the [MIT License](LICENSE).
