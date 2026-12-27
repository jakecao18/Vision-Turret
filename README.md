# Vision-Turret

This project is a shooting turret that fires small rubber balls. It has the capability to use object tracking to automatically shoot at a given target. 

![image.png](https://cdn.hackclub.com/01a23004-1c64-7439-abb3-cf6b716f9d04/image.png)

## Project Overview
I have made this Turret as a personal engineering project focused on exploring computer vision and closed - loop systems. A camera finds a target, then the target's position is turned into pan and tilt angles.

The system will use a camera to detect objects, calculate their positions within the camera frame, and translate those coordinates into physical motor movements. A pan-and-tilt mechanism will allow the turret to follow moving objects with precision.

### Goals
- Develop real-time object detection and tracking using OpenCV
- Implement accurate pan-and-tilt movement using stepper motors and rotary encoders for position feedback, implement PID for precise motor positioning
- A single custom PCB that contains all of the electrical components from this project

## Features
- ~~Live video~~
- ~~Color detection~~
- ~~Turret CAD~~
- ~~PCB design~~
-  Pan - and - Tilt camera + color detection
-  Object tracking and detection
-  Assemble
-  Autonomous Pan - and - Tilt
-  PID motor control
-  Manual control
-  Live web dashboard

## Custom PCB
 
One two-layer board connects the ESP32 to every motor, driver and sensor, so the turret needs no breadboard wiring. It was designed in KiCad 10.
 
![PCB layout](Images/PCB-layout.png)
 
![PCB 3D render](Images/PCB.png)
 
**What is on the board**
 
| Section | Parts | Job |
|---|---|---|
| Controller | ESP32 30-pin dev board | Runs control and communication |
| Steppers | 3x TMC2209 driver modules, 3x JST XH motor plugs | Pan, tilt and lead-screw axes |
| DC motors | 2x DRV8874 driver carriers | Two RK-370 motors for the firing mechanism |
| Servos | PCA9685 module on I2C | Two MG90S servos |
| Encoders | 3x SPI AS5047P headers, 2x ABI AS5047P headers | Shaft angle for every axis |
| Power | 12 V input, fuse, reverse-polarity MOSFET, TVS diode, 2x MP1584EN buck converters | 12 V for steppers, 7.5 V for DC motors, 5 V for logic and servos |
 
**Design notes**
- **Power protection:** 5 A fuse, P-channel MOSFET for reverse polarity (IRF4905 with a 12 V zener on the gate), and a TVS diode on the 12 V input.
- **Rails:** 12 V input, 7.5 V for the DC motors, 5 V for the ESP32 and servos, 3.3 V from the ESP32 for the encoders and driver logic.
- **Routing:** Power and motor tracks are wide (1.5 to 2.0 mm). Signal tracks are 0.2 to 0.25 mm. A GND pour covers both layers.
- **Antenna:** The area under the ESP32 antenna is kept free of copper pour.
- **Stepper UART:** The three TMC2209 drivers share one UART and are told apart by their address pins.
 

## Bill of Materials (BOM)

| Component | Qty | Price | Link | Purpose |
|---|---:|---:|---|---|
| Elegoo ESP32 30-pin dev board (3-pack) | 1 | $15.99 | [Amazon](https://www.amazon.ca/ELEGOO-ESP-WROOM-32-Development-Bluetooth-Microcontroller/dp/B0D8SXGL9C) | Main microcontroller |
| BTT TMC2209 V1.2 stepper driver | 3 | $15.93 | [AliExpress](https://www.aliexpress.com/item/33029587820.html) | Quiet stepper control |
| DRV8874 DC motor driver carrier | 2 | $40.92 | [AliExpress](https://de.aliexpress.com/w/wholesale-drv8874.html) | DC motor control |
| NEMA 17 stepper 17HS4401S, 40 mm | 2 | $24.00 | [AliExpress](https://www.aliexpress.com/item/1005006099292828.html) | Pan and tilt |
| NEMA 17 stepper 17HS08-1004S, 20 mm | 1 | $8.82 | [AliExpress](https://www.aliexpress.com/item/1005002085817269.html) | Lead-screw axis |
| RK-370PH-5030/47 DC motor | 2 | $10.00 | [AliExpress](https://www.aliexpress.com/item/1005009205428038.html) | Firing mechanism |
| MG90S micro servo (4-pack, use 2) | 2 | $11.99 | [Amazon](https://www.amazon.ca/Miuzei-Geared-Helicopter-Arduino-Project/dp/B0CP98TZJ2) | Auxiliary mechanisms |
| PCA9685 servo driver | 1 | $7.32 | [Amazon](https://www.amazon.ca/Aolidsive-Adjustable-Frequency-Robotics-Projects/dp/B0GWRH3984) | Servo control over I2C |
| AS5047P magnetic encoder with magnet | 5 | $50.00 | [Amazon](https://www.amazon.com/AS5047P-Magnetic-Position-Breakout-Compatible/dp/B0DLJ6XDNM) | Position feedback |
| MP1584EN buck converter (2-pack) | 2 | $7.99 | [Amazon](https://www.amazon.ca/DZS-Elec-Converter-Adjustable-Regulator/dp/B07JWGN1F6) | 7.5 V and 5 V rails |
| 12 V 10 A power supply | 1 | $18.99 | [Amazon](https://www.amazon.ca/Universal-Regulated-Switching-Industrial-Transformer/dp/B0CCL86TGY) | System power |
| Power protection parts (IRF4905, 1N4742A, P6KE15CA, SS34) | various | $36.08 | [See `BOM.csv`](BOM.csv) | Reverse-polarity and surge protection |
| Fuse holder and fuses | 2 | $11.08 | [See `BOM.csv`](BOM.csv) | Short-circuit protection |
| Capacitors, resistors, connectors, headers | various | $76.89 | [See `BOM.csv`](BOM.csv) | Filtering, pull-ups and wiring |
| USB webcam | 1 | TBD | N/A | Object detection and tracking |
| Custom PCB | 1 | TBD | N/A | Hardware integration |
 
The full parts list with every link is in [`BOM.csv`](BOM.csv).

## Repository layout
 
```
Vision-Turret/
├── CAD/        CAD files in .step format
├── BOM.csv        Full bill of materials
├── PCB/        PCB files including .kicad_pcb, .kicad_sch, and .kicad_pro
└── README.md
```

## Status
 
The PCB is designed and routed. Next steps are ordering the board and parts, then coding the PID firmware in the meantime
 
