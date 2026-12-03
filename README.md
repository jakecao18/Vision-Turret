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

| # | Component | Specification | URL | Quantity | Purpose |
|---|---|---|---|---:|---|
| 1 | ESP32 | DevKit V1 | [Link](#) | 1 | Main microcontroller |
| 2 | Stepper Motor | NEMA 17 | [Link](#) | 3 | Pan, tilt and additional axis |
| 3 | Stepper Driver | TMC2209 / A4988 | [Link](#) | 3 | Stepper motor control |
| 4 | Rotary Encoder | Incremental encoder | [Link](#) | 3 | Position feedback |
| 5 | Servo Motor | High-torque servo | [Link](#) | 2 | Auxiliary mechanisms |
| 6 | DC Motor | TBD | [Link](#) | 2 | Auxiliary movement |
| 7 | Camera | USB Webcam | [Link](#) | 1 | Object detection and tracking |
| 8 | Power Supply | 12V DC | [Link](#) | 1 | System power |
| 9 | PCB | Custom-designed | N/A | 1 | Hardware integration |
