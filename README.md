# People Counter

A real-time people detection and counting system built with YOLOv4 and JavaCV, designed to track the number of individuals entering and exiting a monitored area over time.

---

## Motivation

My sister worked at a Fortune 500 company where security cameras could watch, count, and monitor people to detect potential threats. That sparked my interest in building a simplified version capable of counting the number of people moving in and out of an area.

---

## How It Works

This project uses **YOLOv4**, a real-time object detection model released in April 2020 that achieved state-of-the-art results on the COCO dataset. YOLOv4 breaks object detection into two steps: regression to identify object positioning via bounding boxes, and classification to determine the object's class. This implementation is built on top of the Darknet framework.

YOLOv4 builds on prior work in the YOLO family and introduces several new contributions: WRC, CSP, CmBN, SAT, Mish activation, Mosaic data augmentation, DropBlock regularization, and CIoU loss — resulting in a stronger detection backbone and improved data augmentation pipeline.

### Algorithm in Action

<img width="560" alt="Algorithm screenshot 1" src="https://github.com/OGPigeon/People-Counter/assets/53824654/386e9888-576b-4d6a-8d90-3a47f6d3333d">
<img width="577" alt="Algorithm screenshot 2" src="https://github.com/OGPigeon/People-Counter/assets/53824654/195f519c-9b15-4eb3-ad53-9a4a83690aa2">

---

## Results

Using [this video](https://www.youtube.com/watch?v=gFRtAAmiFbE), the algorithm counted the number of people entering the area between 12:00 AM and 8:00 AM.

![Amount of people over time](https://github.com/OGPigeon/People-Counter/assets/53824654/f526d4ee-01f7-441f-b0c1-693126f191b1)

---

## Library

Built using [JavaCV](https://github.com/bytedeco/javacv), a Java interface to OpenCV and other computer vision libraries.
