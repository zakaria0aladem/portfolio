---
title: "PET Bottle to 3D-Printer Filament Machine"
collection: portfolio
order: 6
excerpt: "A machine that recycles plastic bottles into 1.75 mm filament, with PID temperature control to stop PET from crystallizing."
header:
  teaser: thumbs/pet-machine.jpg
redirect_from:
  - "/portfolio/PET-Machine/"
---

<img src="{{ site.baseurl }}/images/PET2.png" alt="PET filament machine"> <img src="{{ site.baseurl }}/images/petPCB.jpg" width="300" alt="PET machine electronics">

Developed a PET machine for recycling plastic bottles into 3D printer filament, implementing a PID-controlled heating system to maintain precise extrusion temperatures.

*Sustainability • Mechatronics • Embedded Systems • 3D Printing*

## Overview

Designed and built a cost-effective "PETamontor" machine capable of recycling waste plastic bottles (PET) into functional 3D printer filament. The system utilizes a pultrusion process to cut, heat, and extrude plastic strips into 1.75 mm filament, providing an environmentally friendly alternative to commercial materials.

## Problem

Standard 3D printing filament is expensive (approx. 30 JOD/kg), while plastic waste continues to harm the environment. Creating DIY filament is technically difficult due to:

- **Inconsistent quality:** varying bottle properties can lead to poor filament.
- **Crystallization:** if temperature control is inadequate, PET material crystallizes, changing its density and melting point.
- **Clogging:** improper heating causes material to crystallize inside the hotend.

## Solution

Developed a semi-automated pultrusion machine that:

- Mechanically converts bottles into uniform ribbons using a variable cutter.
- Precisely heats the plastic to 200 °C to soften and reshape it without crystallizing.
- Automates the spooling process using a high-torque gear reduction system.

## System Architecture

- **Mechanical stage:** custom fixture with razor blade for ribbonizing bottles.
- **Thermal stage:** V6 heating block with a 12 V 40 W heater and K-type thermocouple for thermal feedback.
- **Control stage:** Arduino Uno R3 utilizing a PID control loop to manage temperature stability.
- **Drive system:** 12 V high-torque worm gear motor (90 RPM) with PWM speed control.

## Key Features

- **PID temperature control:** solves the crystallization issue by maintaining a stable 200 °C, preventing clogging.
- **Variable cutter:** adjustable blade height to control tape thickness and final filament diameter.
- **High-torque spooling:** 3D-printed gear reduction converts high RPM to the high torque required to pull the filament through the nozzle.
- **Customizability:** allows for the creation of filament in various colors based on the source bottle.

## Hardware & Component Selection

- **Controller:** Arduino Uno R3.
- **Sensors:** MAX6675 K-type thermocouple module for high-temperature readings.
- **Actuators:** JGY-370 worm gear motor (reversible, high torque).
- **User interface:** 16x2 LCD with rotary encoder for menu navigation.
- **Power:** 12 V 10 A AC-DC power supply.

## Technical Implementation

- **Nozzle modification:** drilled standard nozzle to meet the 1.75 mm filament requirement.
- **Thermal logic:** implemented PID algorithm to handle the thermal inertia of the heating block.
- **Motor control:** utilized PWM via a 1203B governor to fine-tune pulling speed.

## Performance

- Successfully reaches and maintains the target temperature of 200 °C.
- Reduces plastic waste by upcycling used bottles.
- Produces usable filament compatible with standard 3D printers.

## Technologies Used

Arduino (C++) · PID control algorithms · Circuit design (power regulation, sensor integration) · CAD & 3D printing (gear reduction, enclosure parts) · Thermal dynamics

## My Role

- Designed the mechanical assembly for the spooler and cutter.
- Selected and integrated electronic components (Arduino, MAX6675, motor drivers).
- Programmed the PID controller to resolve crystallization issues.

## Outcome

Built a functional prototype that successfully turns trash into a manufacturing resource, providing a deep learning experience in joint mechanical and electrical engineering principles.
