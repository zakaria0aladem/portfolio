---
title: "High-Precision Cycloidal Gearbox Design for Robotics"
collection: portfolio
order: 8
excerpt: "A double-disc cycloidal drive designed from scratch in SolidWorks, with a parametric epitrochoid profile for high reduction and low backlash."
header:
  teaser: thumbs/cycloidal-gearbox.jpg
---

<img src="{{ site.baseurl }}/images/cycloidal-gearbox.png" width="300" alt="Cycloidal gearbox">

*Mechanical Design • SolidWorks • Robotics • Power Transmission • Kinematics*

## Overview

Designed a fully functional cycloidal drive from scratch, a specialized speed reducer known for high reduction ratios, compact form factor, and low backlash. The mechanism is engineered for high-accuracy applications such as robotic actuators and precision machine tools.

## Mechanism & Working Principle

The design operates on a kinematic principle where a high-speed input shaft drives an eccentrically mounted bearing. This eccentric motion forces the cycloidal disc to roll along the internal circumference of stationary ring gear rollers.

Due to the geometry where the disc has one fewer lobe than the number of ring gear rollers, a full rotation of the input shaft causes the disc to advance by a single lobe distance in the reverse direction, producing a high reduction ratio.

The reduction behavior follows the relationship where n represents the number of lobes on the disc and N represents the number of rollers on the ring gear.

## Engineering Challenges & Solutions

### Parametric Profile Generation

The core of the design relies on the precise geometry of the cycloidal disc. The tooth profile is based on an epitrochoid curve, traced by a point at a defined distance from the center of a circle rolling around another circle.

Parametric equations were implemented in SolidWorks to generate the cycloidal profile, ensuring smooth contact mechanics and accurate force transmission between the disc lobes and ring gear rollers.

### Vibration Dampening (Double Disc Architecture)

Single-disc cycloidal drives suffer from vibration due to eccentric mass rotation at high speeds. To address this, a double cycloidal drive configuration was implemented.

- Two identical cycloidal discs stacked and offset by 180 degrees out of phase.
- Internal force balancing achieved through phase offset, significantly reducing vibration.
- Improved smoothness and stability at high rotational speeds.

## Technologies Used

SolidWorks (3D modeling & parametric design) · Mathematical modeling (epitrochoid curve generation) · Kinematic analysis
