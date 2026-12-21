---
title: "LIMO Pro: Motion-Capture Localization with Nav2 and Simulink Control"
collection: portfolio
order: 3
excerpt: "OptiTrack pose fed into Nav2 as the map→odom transform, replacing AMCL for drift-free navigation on the AgileX LIMO Pro, plus closed-loop control from MATLAB/Simulink."
header:
  teaser: limo-slam-nav.jpg
---

<a href="https://github.com/zakaria0aladem/limo/blob/main/docs/media/slam_nav_test1.mp4"><img src="{{ site.baseurl }}/images/limo-slam-nav.jpg" alt="SLAM and Nav2 test run on the LIMO Pro"></a>

*ROS 2 • Nav2 • SLAM • Motion Capture • MATLAB/Simulink*

**Code & docs:** [github.com/zakaria0aladem/limo](https://github.com/zakaria0aladem/limo)

## Overview

A tutorial-style workspace for the **AgileX LIMO Pro**: mapping and autonomous navigation with **Nav2**, absolute localization from an **OptiTrack** motion-capture system, and closed-loop control from **MATLAB/Simulink**, all on one robot and documented end to end.

The core idea: a small ROS 2 node (`mocap_map_odom`) turns the OptiTrack pose into the `map → odom` transform, **replacing AMCL** as Nav2's global localizer. Both publish the same transform, so the swap is invisible to the rest of Nav2, but the robot now knows its true, drift-free position with no manual pose initialisation.

```
OptiTrack (Motive) --VRPN--> vrpn_mocap --> mocap_map_odom --map→odom--> Nav2 --> /cmd_vel --> LIMO
```

## Four Workflows

| Level | Workflow | What drives the robot | Localization |
|---|---|---|---|
| 0 | Reactive wandering | Potential field on the LiDAR scan | None |
| 1 | SLAM + AMCL navigation | Nav2 planner + controller | LiDAR ↔ map |
| 2 | Mocap Nav2 | Nav2 planner + controller | OptiTrack (`mocap_map_odom`) |
| 3 | Closed-loop control | Simulink P / PID / LQR, Nav2 bypassed | OptiTrack |

## Highlights

- Map building with `slam_toolbox` and Nav2 speed tuning on the real robot.
- OptiTrack rigid body streamed over VRPN, with map ↔ world registration so the laser scan overlays the map walls.
- MATLAB tools to send goals and routes, run LiDAR obstacle detection, and compare runs (ground truth vs the robot's belief, RMSE and drift) from recorded rosbags.
- Solved real integration problems: Fast DDS shared-memory drops between the container and host, QoS and domain mismatches, and ROS 2 Foxy back-porting.

## Hardware & Software

AgileX LIMO Pro (Jetson Orin Nano, YDLIDAR) · ROS 2 Foxy in Docker · Nav2 · slam_toolbox · OptiTrack Motive + VRPN · MATLAB R2023a + ROS Toolbox · Simulink
