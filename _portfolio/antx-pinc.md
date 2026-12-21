---
title: "Physics-Informed Neural Models of the ANT-X 2-DOF Drone"
collection: portfolio
order: 1
excerpt: "Identifying a quadrotor test rig from real flights: classical, simulation-fit, plain neural network and PINC models, scored on flights they never saw."
header:
  teaser: thumbs/antx-pinc.jpg
---

<img src="{{ site.baseurl }}/images/antx-photo.jpg" width="400" alt="The ANT-X 2-DOF drone on its rails">

*Physics-Informed ML • System Identification • Quadrotors • PyTorch • Control*

**Code & data:** [github.com/zakaria0aladem/antx-pinc](https://github.com/zakaria0aladem/antx-pinc) · MTR615 course project, American University of Sharjah, with Amr Saleh

## Overview

Model-based control of a drone is only as good as the model behind it. The ANT-X 2-DOF drone is a teaching rig that lets a quadrotor only pitch (θ) and slide along a bar (x). Its published constants did not work on our rig: plugged into the pitch equation they scored 0 % on our test flights. The equation is right, but the constants belong to each rig, so they must be found again from real flights.

We did two jobs:

1. **Find the constants three ways:** the classical hand method, a simulation fit, and an inverse physics-informed neural network (PINN).
2. **Build three simulators of the rig:** the equation with a solver, a feed-forward neural network with delay, and a **PINN with control input (PINC)**, the same network constrained to also obey the equation.

<img src="{{ site.baseurl }}/images/antx-system.jpg" width="500" alt="ANT-X rig and its pitch dynamics">

## Method

- 1-DOF pitch and 2-DOF closed-loop flights logged with PX4 at 250 Hz, converted from `.ulg` to CSV.
- Strict train/test split by flight: every model is scored on flights it never saw.
- Output-error rollouts (start from the first measured state, feed the measured command, never correct), scored by VAF, the same method and score as an earlier grey-box study of the rig.
- 5 random seeds per network to measure reliability, not just the best run.

## Results

| 1-DOF hover, unseen flights (VAF %) | doublet 5 | doublet 6 |
|---|---|---|
| Published ANT-X constants | 0.0 | 0.0 |
| Classical hand method | 59.5 | 43.6 |
| Equation, simulation fit | 56.1 | 97.4 |
| Plain NN (5 seeds) | 58.9 ± 2.2 | 97.9 ± 0.3 |
| **PINC (5 seeds)** | **65.6 ± 1.7** | **98.9 ± 0.2** |

- **Commands never flown:** holding a constant moment for 1 s, PINC kept 95.3 % VAF against 76.9 % for the plain network.
- **Closed-loop position:** PINC reached 99.35 % on position and 86.8 % on acceleration, against 58.7 % acceleration for the published grey-box model. All 5 PINC seeds worked, while 1 of 5 plain-network seeds diverged.
- With plenty of clean data the plain network fits measured flights slightly better; the PINC wins where data is scarce or the input is new.

<img src="{{ site.baseurl }}/images/antx-new-commands.jpg" width="700" alt="PINC vs plain NN on commands never flown">

## Technologies Used

Python · PyTorch · NumPy / SciPy · PX4 flight logs (pyulog) · Jupyter · LaTeX
