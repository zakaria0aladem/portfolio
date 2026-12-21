---
title: "5-DOF Underwater Drone (ROV)"
collection: portfolio
order: 4
excerpt: "End-to-end design and testing of a 5-DOF underwater ROV with Pixhawk + Raspberry Pi and real-time YOLOv8 lionfish detection."
header:
  teaser: thumbs/underwater-rov.jpg
redirect_from:
  - "/portfolio/1-Under water-drone/"
---

<img src="{{ site.baseurl }}/images/rov.jpg" alt="5-DOF underwater ROV">

End-to-end design and testing of a 5-DOF underwater ROV based on the CPS5 design.

*Robotics • Mechatronics • Computer Vision • Embedded Systems • AI • Underwater Engineering*

## Overview

Built a 5-DOF underwater ROV based on the CPS5 design, taking ownership of the full engineering workflow. Adapted the mechanical structure in SolidWorks, integrated the electronics stack (Pixhawk, Raspberry Pi, ESCs, motors, sensors), and designed custom wiring and waterproof housings.

Performed bench testing of power distribution, motor control, communication, and sensors before moving to pool testing. Diagnosed and resolved issues including leaks, unstable buoyancy, electrical noise, and motor calibration through iterative design improvements such as sealing upgrades, wiring reorganization, ferrite filtering, and control parameter tuning.

<img src="{{ site.baseurl }}/images/rov-electronics-pipe.jpg" width="300" alt="ROV electronics tube">

## Project Objectives

- Achieve stable movement with 5 brushless DC motors.
- Integrate a dual-controller architecture (Raspberry Pi 4 & Pixhawk).
- Implement real-time AI vision for underwater threat detection (lionfish).
- Ensure structural integrity at depths up to 85 meters.

## System Design

### Mechanical System

- Modular frame combining CNC-machined and 3D-printed PLA components.
- Cylindrical pressure vessel made of 5 mm thick acrylic (PMMA).
- Calculated safety factor: ~11.7 at target depth.
- Waterproofing via dual O-ring grooves and epoxy-sealed cable feedthroughs.
- Hydrodynamic optimization resulting in a maximum velocity of 1.5 m/s.

<img src="{{ site.baseurl }}/images/rovStress.jpg" width="300" alt="Pressure vessel stress analysis">

### Propulsion & Maneuverability

- 5-degree-of-freedom thrust vectoring.
- Horizontal thrusters (x2): Sunnysky 980 KV motors for longitudinal motion and yaw.
- Vertical thrusters (x3): A2212 930 KV motors in a triangular configuration for heave, pitch, and roll.
- Custom 3D-printed propellers (60 mm horizontal, 50 mm vertical) optimized for torque in dense water.

### Electrical & Power Architecture

**Dual-controller system**

- Raspberry Pi 4: handles high-level tasks, BlueOS, and AI vision processing.
- Pixhawk (ArduSub): manages low-level flight control, sensor fusion (IMU/barometer), and PWM motor signals.

**Power system**

- 3S2P Li-ion battery pack with integrated BMS.
- Power distribution: 12 V for thrusters/lights, regulated 5 V for logic.
- Safety: 60 A main fuse and MOSFET-based battery switching circuit.

## AI and Vision System

- Detection model: YOLOv8n (nano) trained specifically to identify invasive lionfish in the Red Sea.
- Edge AI: real-time inference performed locally on the Raspberry Pi 4 to minimize latency.
- Visual enhancement: high-intensity LEDs integrated for low-light deep-sea visibility.
- Communication: tethered Ethernet connection for low-latency H.264 video streaming and telemetry to QGroundControl.

<img src="{{ site.baseurl }}/images/rovVision.png" width="300" alt="Lionfish detection">

## Control & Ground Station

- Software stack: BlueOS (onboard) paired with QGroundControl (surface).
- Input: PS4 controller mapped for intuitive manual navigation.
- Sensors: MS5837 depth sensor, MPU6000 IMU, and magnetometer for stabilized "Depth Hold" and "Stabilize" modes.

<img src="{{ site.baseurl }}/images/rovControl.png" width="500" alt="Control architecture">

## Results & Specifications

- Max depth: 85 meters.
- Max speed: 1.5 – 2.0 m/s.
- Endurance: approximately 14.1 minutes at adjusted peak power.
- Functionality: successfully demonstrated real-time hazard detection and stable 5-DOF underwater maneuvering.

## Technologies Used

Raspberry Pi 4 & Pixhawk 2.4.8 · YOLOv8 & PyTorch · BlueOS & ArduSub · QGroundControl · SolidWorks (hydrodynamic simulation) · BLHeli (ESC programming)

## Project Team

- Students: Hossam Aladham, Hazem Almasri, Yaman Abu Lebdeh, Hisham Alsaif, Zaid Aldasht, Zakaria Aladem
- Supervisor: Prof. Mohammad Abu Zalata
