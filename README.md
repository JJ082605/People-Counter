<div align="center">

# People Counter

**Counts the people in a video, frame by frame, with YOLOv4 and JavaCV.**

![Java](https://img.shields.io/badge/Java-Swing-ED8B00?logo=openjdk&logoColor=white)
![JavaCV](https://img.shields.io/badge/JavaCV-OpenCV%20DNN-5C3EE8?logo=opencv&logoColor=white)
![YOLOv4](https://img.shields.io/badge/YOLOv4-Darknet%20%C2%B7%20COCO-00FFFF)
![FFmpeg](https://img.shields.io/badge/FFmpeg-frame%20grabber-007808?logo=ffmpeg&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-optional-76B900?logo=nvidia&logoColor=white)

[Features](#-features) · [How it works](#%EF%B8%8F-how-it-works) · [Results](#-results) · [Getting started](#-getting-started) · [Project layout](#-project-layout)

</div>

---

People Counter reads a video file, runs every frame through a YOLOv4 object detector and counts how many of the detected objects are people. Each detection is outlined on the frame in a Swing window, and the person count is printed next to a running timestamp, so you can see how busy an area is over time.

My sister worked at a Fortune 500 company where security cameras could watch, count and monitor people to detect potential threats. That got me interested in building a simpler version that counts the people moving through an area.

## ✨ Features

- **YOLOv4 detection**: loads the Darknet `yolov4.cfg` / `yolov4.weights` model with OpenCV's DNN module and the COCO class names from `coco.names`.
- **People counting**: keeps the detections whose class is `person` and prints the count for every frame.
- **Live preview**: draws a red box around every detection and shows the frame in a Swing window.
- **Timestamps**: a clock advances with each frame (start time and fps are set at the top of `MainWindow`), so the counts can be plotted against time of day.
- **Video input** through JavaCV's `FFmpegFrameGrabber`; there is also a `Screenshot` helper that captures part of the screen with `java.awt.Robot`.
- **GPU when available**: switches to the CUDA backend automatically if OpenCV can see a CUDA device.
- **Filtering**: confidence threshold 0.5 and non-maximum suppression at 0.4 to remove overlapping boxes.

## ⚙️ How it works

```
 video file ──▶ FFmpegFrameGrabber ──▶ BufferedImage
                                           │
                                           ▼
                          convert to Mat, BGRA ─▶ BGR
                                           │
                                           ▼
             YOLONet.predict()   (OpenCV DNN, 608×608 input blob)
                 │  scores above 0.5  ──▶  NMS (0.4)
                 ▼
        List<ObjectDetectionResult>  (class, confidence, box)
                 │
       ┌─────────┴──────────┐
       ▼                    ▼
 count "person"       draw red boxes
 + print with         on the frame and
 the timestamp        refresh the Swing window
```

[YOLOv4](https://github.com/AlexeyAB/darknet) is a real-time object detector trained on the COCO dataset. It predicts bounding boxes (where an object is) and class scores (what it is) in a single pass. Compared with earlier YOLO versions it adds techniques such as CSP, Mish activation, Mosaic data augmentation, DropBlock regularization and CIoU loss.

### Algorithm in action

<img width="560" alt="Algorithm screenshot 1" src="https://github.com/OGPigeon/People-Counter/assets/53824654/386e9888-576b-4d6a-8d90-3a47f6d3333d">
<img width="577" alt="Algorithm screenshot 2" src="https://github.com/OGPigeon/People-Counter/assets/53824654/195f519c-9b15-4eb3-ad53-9a4a83690aa2">

## 📊 Results

Using [this video](https://www.youtube.com/watch?v=gFRtAAmiFbE), I counted the number of people in the area between 12:00 AM and 8:00 AM.

![Amount of people over time](https://github.com/OGPigeon/People-Counter/assets/53824654/f526d4ee-01f7-441f-b0c1-693126f191b1)

## 🚀 Getting started

The repo holds only the Java source (no Maven or Gradle file), so set it up as a plain Java project in your IDE.

1. **Add JavaCV** to the project, for example the `org.bytedeco:javacv-platform` artifact, which bundles OpenCV and FFmpeg. The code also imports `org.opencv.core.CvType`, so make sure the OpenCV Java classes are on the classpath.
2. **Download the YOLOv4 files** into the folder you run from (the code loads them by these names):
   - [`yolov4.cfg`](https://raw.githubusercontent.com/AlexeyAB/darknet/master/cfg/yolov4.cfg)
   - [`yolov4.weights`](https://github.com/AlexeyAB/darknet/releases/download/darknet_yolo_v3_optimal/yolov4.weights)
   - [`coco.names`](https://raw.githubusercontent.com/AlexeyAB/darknet/master/data/coco.names)
3. **Point it at your video**: change the path passed to `new FFmpegFrameGrabber(...)` in `MainWindow.main`. You can also set `Starthr`, `Startmin` and `fps` at the top of `MainWindow` to match your footage.
4. **Run** `com.company.MainWindow`. A window opens with the boxed frames, and the console prints the number of detected objects and a line like `Number of people are: <count> in <hh>:<mm>:<ss>` for each frame.

A CUDA-capable GPU makes this much faster. On a CPU, the YOLONet notes suggest a smaller network size or a tiny YOLO variant.

## 📁 Project layout

```
People-Counter/
└── src/com/company/
    ├── MainWindow.java   # Entry point: reads the video, counts people, draws boxes, shows the Swing window
    ├── YOLONet.java      # Loads the Darknet model with OpenCV DNN and returns detections (confidence + NMS)
    └── Screenshot.java   # Helper that captures the whole screen or a region with java.awt.Robot
```

## 🙏 Credits

- [JavaCV](https://github.com/bytedeco/javacv): Java interface to OpenCV, FFmpeg and other computer vision libraries.
- `YOLONet.java` is based on the YOLO example by Florian Bruggisser (MIT License, notice kept in the file).
- YOLOv4 model and config from [AlexeyAB/darknet](https://github.com/AlexeyAB/darknet).
