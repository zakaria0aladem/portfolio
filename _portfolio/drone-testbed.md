---
title: "2-DOF Drone Testbed: STM32 Control, IoT Dashboard and Simulator"
collection: portfolio
order: 2
excerpt: "Pitch/yaw quadrotor rig with 500 Hz control on an STM32F407, a Raspberry Pi 5 MQTT gateway with camera tracking, live dashboards, and a PC simulator that runs the real firmware."
header:
  teaser: thumbs/drone-testbed.jpg
---

<img src="{{ site.baseurl }}/images/drone-testbed-photo.jpg" width="400" alt="The 2-DOF drone testbed">

*Embedded Systems • Control • IoT • ROS 2 • Simulation*

**Code:** [github.com/zakaria0aladem/2DOF-Drone-Testbed](https://github.com/zakaria0aladem/2DOF-Drone-Testbed) · MTR520 Embedded Systems for Mechatronics, American University of Sharjah, Fall 2026, with Amr Saleh

## Overview

The testbed is a quad-X frame on two joints (pitch and yaw). An STM32F407 (Hiwonder ROS Robot Controller) reads the IMU and the two joint encoders and runs the pitch and yaw controllers at 500 Hz. A Raspberry Pi 5 is the gateway: it talks to the STM32 over USB serial, does colour tracking with the camera, and connects the rig to an MQTT broker. Node-RED and web dashboards show live telemetry and send references, gains and disarm commands.

```
Dashboards <--MQTT--> Broker <--MQTT/Wi-Fi--> Raspberry Pi 5 <--USB serial--> STM32F407 --> ESC + 4 motors
                                              (camera)                          ^
                                                                        IMU + 2 encoders
```

## System

- **Firmware (STM32CubeIDE):** pitch and yaw control at 500 Hz, QMI8658 IMU over I2C, two E8T-720 quadrature encoders on hardware timers, 4-in-1 ESC driven by PWM, gyro calibration at power-up.
- **Gateway (Raspberry Pi 5):** serial protocol to the board, MQTT bridge running as a systemd service, Camera Module 3 colour tracking, data logging.
- **IoT:** Mosquitto broker and a Node-RED dashboard with live pitch/yaw charts, motor gauges, gain tuning, camera tracking and a digital twin.
- **ROS 2 bonus:** containerised ROS 2 packages for the rig, visualised in Foxglove.

<img src="{{ site.baseurl }}/images/drone-testbed-dashboard.jpg" alt="Node-RED dashboard with live pitch and yaw charts">

<img src="{{ site.baseurl }}/images/drone-testbed-pitch-steps.jpg" alt="Pitch step responses on the real rig">

## Firmware-in-the-loop Simulator

To develop without the board, we built a simulator that pretends to be the Hiwonder board (STM32F407 at 168 MHz) wired to the testbed: 4 ESCs and motors, the 2 joint encoders and the IMU. It runs the same `.bin`/`.elf` that STM32CubeIDE builds, instruction by instruction, so the code, HAL and interrupts behave like on the board. The motors push the frame, the frame moves, the encoders count and the IMU feels it. A GUI shows the frame, the ESC states and the serial output, and lets you press the board keys or push the frame by hand.

## Technologies Used

STM32F407 · C (STM32 HAL) · Raspberry Pi 5 · Python · MQTT (Mosquitto) · Node-RED · OpenCV · ROS 2 · Foxglove
