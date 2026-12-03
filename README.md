# Vision-Turret

This project is a shooting turret that fires small rubber balls. It has the capability to use object tracking to automatically shoot at a given target. 

![image.png](https://cdn.hackclub.com/01a23004-1c64-7439-abb3-cf6b716f9d04/image.png)

## Project Overview
I have made this Turret as a personal engineering project focused on exploring computer vision and closed - loop systems

The system will use a camera to detect objects, calculate their positions within the camera frame, and translate those coordinates into physical motor movements. A pan-and-tilt mechanism will allow the turret to follow moving objects with precision.

### Goals
- Develop real-time object detection and tracking using OpenCV
- Implement accurate pan-and-tilt movement using stepper motors and rotary encoders for position feedback, implement PID for precise motor positioning

## Features
- ~~Live video~~
- ~~Color detection~~
- ~~Turret CAD~~
-  Pan - and - Tilt camera + color detection
-  Object tracking and detection
-  Assemble
-  Autonomous Pan - and - Tilt
-  PID motor control
-  Manual control
-  Live web dashboard

## Bill of Materials (BOM)

| Component | Quantity | Price | URL | Purpose |
|---|---:|---:|---|---|
| ESP32 DevKit V1 | 1 | TBD | [Link](#) | Main microcontroller |
| NEMA 17 Stepper Motor | 3 | TBD | [Link](#) | Pan, tilt and additional axis |
| TMC2209 / A4988 Driver | 3 | TBD | [Link](#) | Stepper motor control |
| Incremental Rotary Encoder | 3 | TBD | [Link](#) | Position feedback |
| High-Torque Servo Motor | 2 | TBD | [Link](#) | Auxiliary mechanisms |
| DC Motor | 2 | TBD | [Link](#) | Auxiliary movement |
| USB Webcam | 1 | TBD | [Link](#) | Object detection and tracking |
| 12V DC Power Supply | 1 | TBD | [Link](#) | System power |
| Custom PCB | 1 | TBD | N/A | Hardware integration |
