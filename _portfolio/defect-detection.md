---
title: "Defect Detection System for an Industrial Production Line (YOLOv8)"
collection: portfolio
order: 5
excerpt: "Real-time YOLOv8 + MQTT inspection on the InJo 4.0 line: detects assembly defects and sends accept/reject commands automatically."
header:
  teaser: thumbs/defect-detection.jpg
redirect_from:
  - "/portfolio/industrial-DefectDetector/"
---

<img src="{{ site.baseurl }}/images/Defect-Detection.png" width="500" alt="Defect detection system">

Real-time system using YOLOv8 and MQTT to detect assembly defects and automate accept/reject decisions, enhancing speed and reliability.

**Code:** [github.com/zakaria0aladem/production-line-defect-detector](https://github.com/zakaria0aladem/production-line-defect-detector) · **Video:** [LinkedIn post](https://www.linkedin.com/posts/zakaria-aladem-7b1659224_%D8%AE%D9%84%D8%A7%D9%84-%D8%AA%D8%AF%D8%B1%D9%8A%D8%A8%D9%8A-%D9%81%D9%8A-injo40-%D8%B9%D9%85%D9%84%D8%AA-%D8%B9%D9%84%D9%89-%D9%85%D8%B4%D8%B1%D9%88%D8%B9-%D9%8A%D8%AC%D9%85%D8%B9-activity-7393681430783975424-EyMQ)

*Computer Vision • Industrial Automation • IoT • Deep Learning*

## Demo

<a href="https://github.com/zakaria0aladem/production-line-defect-detector/blob/main/docs/demo.mp4"><img src="{{ site.baseurl }}/images/defect-demo.jpg" width="600" alt="Defect detector demo on the production line"></a>

The robot places the product, the system detects it and compares it with the expected product: a correct product gets **ACC**, and a product with a missing cylinder gets **REJ**. Click the image for the full demo video.

## Overview

Designed and implemented an automated defect detection system for an industrial production line at InJo 4.0, using YOLOv8 for real-time visual inspection and MQTT for seamless integration with robotic and SCADA systems.

The system performs post-assembly quality control, automatically accepting or rejecting products based on detected components and expected configurations.

## Problem

Manual inspection was:

- Slow and inconsistent
- Error-prone under high throughput
- Difficult to synchronize with robotic assembly

## Solution

Built an end-to-end AI-based inspection pipeline that:

- Detects assembled components (top, bolt, bottom)
- Generates a unique product code
- Compares detected configuration with expected assembly
- Sends ACC / REJ commands to the production system in real time

## System Architecture

- YOLOv8 object detection for component recognition
- Python + Ultralytics for training and inference
- MQTT (paho-mqtt) for real-time communication
- Robot state synchronization to ensure inspection only occurs when the product is ready

## Key Features

- Real-time inspection after robot assembly confirmation
- Component-level verification (missing or incorrect parts)
- Automatic decision-making (accept / reject)
- Robust timing control to prevent duplicate commands
- Designed for industrial reliability, not demos

## Dataset & Training

- Custom dataset annotated using CVAT
- YOLO format (YOLOv8 / YOLO 1.1)
- Multiple product configurations and defect classes
- Data augmentation (rotation, scaling, color jitter)
- Model: YOLOv8s, GPU-accelerated training
- Evaluation using mAP, precision, recall, and qualitative predictions

## Performance

- Accurate detection of assembled components
- Reliable rejection of defective products
- Stable real-time operation on production line timing constraints

## Technologies Used

YOLOv8 (Ultralytics) · Python · PyTorch · MQTT (paho-mqtt) · CVAT · Industrial automation protocols
