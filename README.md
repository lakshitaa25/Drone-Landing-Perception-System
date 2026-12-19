# Drone Landing Perception System

## dev/creator = tubakhxn

### Vision-Based Target Tracking, Approach Estimation & Landing Guidance

A real-time computer vision project that analyzes drone footage and generates a visual landing perception interface.

The system detects and tracks a drone, estimates its relative motion, and projects a perspective-aware approach corridor toward a virtual landing zone. It combines temporal tracking, motion analysis, smoothing, trajectory estimation, and real-time visualization to simulate components of a drone landing perception pipeline.

Built for computer vision experimentation, visualization, and autonomous systems research.

---

# Overview

Autonomous landing requires a system to understand the relative position and motion of an aircraft during its approach toward a landing area.

This project explores that concept using monocular video and computer vision.

Given a video input, the system can:

* Detect and track a drone
* Maintain a persistent target track
* Smooth detection and motion estimates
* Estimate relative approach behavior
* Generate a virtual landing zone
* Project a perspective-aware approach corridor
* Calculate visual alignment and offset metrics
* Display real-time telemetry and tracking status
* Render the processed perception output as a video

The result is a visual prototype inspired by UAV perception and autonomous landing systems.

---

# Features

## Real-Time Drone Detection & Tracking

The system detects the drone and maintains a stable target position across video frames.

The tracking pipeline can combine:

* Motion-based detection
* Contrast and contour analysis
* Temporal tracking
* Position prediction
* Optional object detection assistance

A persistent tracking state helps maintain the target even when detections become temporarily unstable.

---

## Temporal Smoothing

Raw computer vision detections can be noisy.

The system applies temporal filtering to smooth:

* Drone position
* Bounding box coordinates
* Target center
* Motion trajectory
* Landing corridor geometry
* Landing zone position
* Confidence values
* HUD telemetry

This creates a more stable perception visualization and reduces jitter between frames.

---

## Landing Approach Estimation

The system generates a visual approach path between the tracked drone and a virtual landing region.

The visualization includes:

* Perspective-aware approach boundaries
* Center guidance line
* Semi-transparent approach corridor
* Relative alignment estimation
* Lateral offset estimation
* Vertical offset estimation
* Estimated approach direction

The geometry dynamically updates based on the tracked drone position and motion.

---

## Virtual Landing Zone

A virtual landing region is rendered into the video using perspective-aware geometry.

The landing visualization includes:

* Four landing-zone corner markers
* Dashed perimeter geometry
* Semi-transparent landing surface
* Perspective-aware quadrilateral
* Animated scanning effects
* Dynamic approach alignment

The landing zone acts as a visual target for the perception system.

---

## Relative Motion & Depth Estimation

The system estimates relative approach behavior using visual information such as:

* Target scale changes
* Bounding box size
* Frame-to-frame motion
* Trajectory direction
* Temporal position history

These estimates are used to generate normalized telemetry and approach metrics.

The displayed measurements are visual estimates intended for experimentation and visualization.

---

# Tracking States

The perception system can transition between multiple states:

```text
SEARCHING
ACQUIRED
TRACKING
LOCKED
APPROACHING
```

State transitions are temporally filtered to avoid rapid switching or visual flickering.

---

# Telemetry Interface

The real-time HUD can display metrics such as:

* FPS
* Frame number
* Tracking status
* Target confidence
* Alignment score
* Estimated distance
* Lateral offset
* Vertical offset
* Approach angle
* Landing confidence

Example output:

```text
STATUS: LOCKED
TRACK ID: 01

CONFIDENCE: 92%
ALIGNMENT: 87%

EST. DISTANCE: 24.8 m
LATERAL OFFSET: 0.8 m
VERTICAL OFFSET: 0.4 m

APPROACH ANGLE: -5.0 deg
LANDING CONFIDENCE: 91%
```

---

# 3D-Style Perception Visualization

The system renders a secondary perception panel showing a simplified representation of:

* Drone position
* Landing target
* Relative trajectory
* Motion history
* Estimated approach direction

This creates a 3D-style visualization of the drone's movement toward the landing area.

---

# Processing Pipeline

```text
VIDEO INPUT
     |
     v
FRAME PROCESSING
     |
     v
DRONE DETECTION
     |
     v
TEMPORAL TRACKING
     |
     v
POSITION SMOOTHING
     |
     v
MOTION / APPROACH ESTIMATION
     |
     v
LANDING ZONE GENERATION
     |
     v
PERSPECTIVE CORRIDOR PROJECTION
     |
     v
HUD + TELEMETRY RENDERING
     |
     v
OUTPUT VIDEO
```

---

# Installation

Clone the repository:

```bash
git clone https://github.com/tubakhxn/Drone-Landing-Perception-System.git
```

Move into the project directory:

```bash
cd Drone-Landing-Perception-System
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

# Usage

Run the system with a video:

```bash
python main.py input.mp4
```

The processed perception video is automatically saved to:

```text
output/input_perception.mp4
```

The output directory is created automatically if it does not already exist.

---

# Demo Mode

Run the project without providing a video:

```bash
python main.py
```

Demo mode automatically generates a synthetic perception demonstration.

The demo includes:

* Animated drone tracking
* Smooth trajectory motion
* Landing-zone visualization
* Perspective-aware approach corridor
* Dynamic telemetry
* Tracking state transitions
* Confidence updates
* Animated HUD elements

The generated demo is saved to:

```text
output/demo_perception.mp4
```

---

# Project Structure

The project is intentionally lightweight and easy to run.

```text
Drone-Landing-Perception-System/
│
├── main.py
├── requirements.txt
│
└── output/
```

---

# Technology Stack

* Python
* OpenCV
* NumPy
* Computer Vision
* Object Tracking
* Motion Analysis
* Temporal Filtering
* Perspective Geometry

Optional detection models may be used to assist the tracking pipeline.

---

# Applications

This project explores concepts relevant to:

* UAV perception
* Drone tracking
* Vision-based landing research
* Autonomous systems visualization
* Landing target analysis
* Motion estimation
* Robotics perception
* Computer vision prototyping

---

# Important Note

This project is an experimental computer vision and visualization system.

Estimated distance, alignment, landing confidence, and other telemetry values are derived from visual heuristics and relative motion analysis. These values should not be interpreted as certified physical measurements.

The system is intended for:

* Educational purposes
* Computer vision experimentation
* Research prototyping
* Visualization of UAV perception concepts

It is not intended for direct real-world flight control or safety-critical autonomous operation.

---

# License

MIT License

---

## Developer

**dev/creator = tubakhxn**
## My contributions
- Set up and ran the project on Windows with a clean virtual environment.
- Resolved an OpenCV 5 crash in the Kalman filter (`kf.predict()`) by pinning `opencv-python<5` in a new `requirements.txt`.
- Added per-frame telemetry CSV export (`output/demo_telemetry.csv`) to demo mode in `main.py`.
- Benchmarked the pipeline on real footage and documented setup and limitations.
- Original project by tubakhxn: https://github.com/tubakhxn/Drone-Landing-Perception-System

## Demo
![Demo](demo.png)

## Test results
Tested on a 1920x1080, 30 fps aerial aircraft clip (215 frames, downscaled to 1280x720 for processing).
- Processing time: 76.2 seconds (~2.8 FPS on a laptop CPU, slower than real time).
- The target was tracked reliably after the initial lock-on period.
- The on-screen confidence value is the tracker's internal score, not a measured accuracy.

## Known limitation
In the first second of the test clip (frame 34), the tracking box lagged behind the aircraft and sat on empty sky, even though on-screen confidence showed ~75%. Because the tracker smooths positions over time, fast or newly appearing targets can lag before locking on.

![Failure case](Screenshot 2026-12-19 202412.png)
