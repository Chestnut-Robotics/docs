# Aero UMI specifications

Current production revision.

## Kinematics and matching

| Specification | Value |
|---|---|
| Matched hand | 18-DoF Aero Hand, joint for joint |
| Degrees of freedom | 18 (15 measured + 3 coupled) |
| Tracked axes | Four fingers: 3 each (MCP abduction/adduction and flexion, PIP flexion) · thumb: 3 (CMC abduction/opposition, MCP and IP flexion) |
| Mapping | Direct joint-to-joint passthrough to the 15 active DoF of Aero Hand |

## Joint sensing and accuracy

| Specification | Value |
|---|---|
| Encoders | Miniature absolute magnetic encoders on all 15 measured joints, resistant to EMI and vibration |
| Angular resolution | ≤ 0.05° (14 to 16 bit) |
| Joint repeatability | 0.1° |
| Tracking accuracy (MPJPE) | ≤ 5.0 mm as worn · ≤ 2.0 mm calibrated |
| Calibration | Factory product-of-exponentials calibration with real-time deflection compensation |

## Tactile

About 500 channels on six modules (five fingertips and the palm). Fingertips measure normal and shear force at 0.1 N resolution; the palm measures normal force. Channel layout, range and wiring are in [Tactile interface](tactile.md).

## Data, sync and tracking

| Specification | Value |
|---|---|
| Clock | Single hardware-triggered clock line, no OS scheduling jitter |
| Cross-stream alignment | < 1 ms, verified on every episode |
| Streams | Hand joint angles · tactile force · wrist 6-DoF pose (optional, wrist tracker) · wrist RGB (optional, wrist camera) · egocentric video and head pose (optional, Aero Ego Headband) |
| Connectivity | USB-C wired · Wi-Fi 6E wireless |
| Output | Packets with hardware timestamps, over ROS 2, ZeroMQ or gRPC |

## Ergonomics and environment

| Specification | Value |
|---|---|
| Weight | 320 g, including cables and straps |
| Hand size fit | Optimized for 50th-percentile adult male hands, fits 40th to 70th, sliding joints adapt to finger length |
| Time to put on | < 10 s, hook-and-loop straps |
| Operating environment | 0–45 °C, 10% to 90% RH, non-condensing |

## Optional modules

### Aero Ego Headband

See [Aero Ego Headband](head-module.md).

### Wrist tracker

| Specification | Value |
|---|---|
| Wrist pose | 6-DoF tracking with optical-inertial fusion |
| Optical markers | At least 13 infrared LEDs (850 nm) |
| Inertial measurement unit | 6-axis IMU sampled at 1,000 Hz |
| Magnetometer | 3-axis |
| External battery | 5,000 mAh, connected over USB-C |

### Wrist camera

| Specification | Value |
|---|---|
| Camera type | Monocular RGB camera with rolling shutter |
| Resolution and frame rate | 1280 × 720 at 30 fps |
| Field of view | 140° horizontal × 110° vertical |
| Coverage | Wrist-mounted view of the palm-side workspace |
