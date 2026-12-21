---
title: "High-Speed Line Follower Robot"
collection: portfolio
order: 7
excerpt: "ESP32 line follower with a 10-sensor array and PID steering, built for the Line Follower 2025 competition (~50 teams)."
header:
  teaser: thumbs/line-follower.jpg
---

<img src="{{ site.baseurl }}/images/lineFollower.jpg" width="300" alt="Line follower robot">

High-speed autonomous line follower robot using PID control on ESP32, designed and tested in a large-scale university competition.

*Robotics • Embedded Systems • Control • PID • ESP32*

## Overview

Designed and built a high-speed autonomous line follower robot for the Line Follower 2025 Competition, organized by ELCoM Team – Hashemite University. The robot competed in a large-scale event with ~50 teams, undergoing multiple elimination rounds over a 12-hour competition.

**Robot constraints**

- Max size: 25 × 25 cm
- No AI / vision, classic control only

## Robot Design

### Mechanical

- Maximum length ~24 cm (near competition limit)
- Acrylic chassis (3 mm laser-cut)
- Rear-biased weight distribution to reduce rotational inertia
- Tradeoff: long body reduced tight-turn performance → mitigated by adding side sensors

### Drive System

- Differential drive (2 DC motors)
- L298N motor driver
- PWM speed control using ESP32 hardware timers

### Sensing

- 10 IR line sensors: QTR-8RC array (main) + 2 additional side sensors for sharp turns and recovery
- Digital thresholding used instead of analog readings, since analog values proved unstable under lighting variation

### Electronics & Power

- ESP32 microcontroller
- 3× Li-ion batteries (12 V nominal)
- Step-down regulator to the 3.3 V ESP32 rail, to bypass ESP32 internal regulator overheating under load

## Control Strategy

**Line detection**

- Weighted sensor array for position estimation
- Sensor weights mapped from left to right to compute lateral error
- Fallback logic when the line is temporarily lost (uses last valid error)

**PID control**

- Closed-loop PID controller for steering correction, tuned empirically for the competition track
- Parameters: Kp = 45, Ki = 0.0001, Kd = 60

**Motion logic**

- Normal operation: PID-based differential speed control
- Sharp turns: dedicated recovery routines (sharpLeft / sharpRight), motors briefly reversed until the line is reacquired
- Start sequence via physical push button

## Software

- Platform: ESP32 (Arduino framework), QTRSensors library
- Hardware PWM (ESP32 LEDC), serial PID telemetry for tuning, modular motor and sensor functions
- Two independently developed control implementations were tested (my version + teammate's), sharing the same control philosophy

## Results & Lessons Learned

- Successfully completed all competition rounds
- Robot behavior was stable and predictable under high-speed conditions
- Key limitations: excessive chassis length limited cornering; future versions should shorten the frame by 5–7 cm
- Reinforced the importance of sensor placement over brute-force speed, clean power design on ESP32-based systems, and robust line-loss recovery logic

## Technologies Used

ESP32 · QTR-8RC IR sensor array · PID control · PWM motor control · Embedded C++ (Arduino)

## My Role

Mechanical layout decisions · Power system design · PID tuning and control logic · Sensor weighting and recovery behavior · Debugging under competition conditions
