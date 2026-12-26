# Interview Preparation — Automated Food Preparation System

## Elevator Pitch

> "I am developing an automated food preparation system using an ESP32-S3 and Arduino-based distributed control architecture. The machine uses stepper motors, motor drivers and relay-controlled liquid dispensing to automate ingredient handling and preparation sequences. I developed the motor-control logic for mechanisms such as onion handling, tomato handling, chopping and grinding. I also designed recipe-specific sequences and worked on ESP32-to-Arduino serial communication so that the main controller can coordinate additional functions. The project also involves load-cell-based measurement, distance sensing and a controlled heating subsystem."

## Key Questions to Prepare

1. Why use ESP32-S3 instead of an Arduino alone?
2. Stepper motor vs. DC motor — where is each used here?
3. How does a TB6600 driver use STEP and DIR signals?
4. How do you calculate stepper motor RPM from step frequency?
5. Why is UART suitable between ESP32-S3 and Arduino?
6. Why are common ground and 5 V → 3.3 V level shifting essential?
7. How does the BTS7960 high-current H-bridge work?
8. How do HX711 and a 5 kg load cell measure ingredient weight?
9. How does a VL53L0X / VL53L1X ToF sensor estimate cartridge level?
10. How would you implement emergency stop and missed-step recovery?
