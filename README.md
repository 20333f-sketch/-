# ECMD Dataset — Calibration Details

> Source: [https://arclab-hku.github.io/ecmd/calibration/](https://arclab-hku.github.io/ecmd/calibration/)

This document summarises the calibration procedure used for the **ECMD (Event-Centric Multisensory Driving Dataset)** published by the Adaptive Robotics Controls Lab (ArcLab), The University of Hong Kong.

---

## Calibration results & rosbag downloads

| Sensor | Download |
|---|---|
| Event camera | [Link](https://connecthkuhk-my.sharepoint.com/:f:/g/personal/chenpyhk_connect_hku_hk/En4MRwysnOhEtz4JMyhPnvIBial20ZcoHS-BQwP9AwgWmw?e=t7di03) |
| Industrial camera | [Link](https://connecthkuhk-my.sharepoint.com/:f:/g/personal/chenpyhk_connect_hku_hk/EgwWtkPXJjxPkmcKzrbb3X8B6BiH9xTX8j3T4zMdvxedzQ?e=PNgflc) |
| Infrared camera | [Link](https://connecthkuhk-my.sharepoint.com/:f:/g/personal/chenpyhk_connect_hku_hk/EqLSEhm6rnpFgRfSGYrcIXUB-8qJQSGbFnfc2nhk6jWcsw?e=e53qW9) |
| LiDAR | [Link](https://connecthkuhk-my.sharepoint.com/:f:/g/personal/chenpyhk_connect_hku_hk/EpQnRgY2wlFPrOvttvxO9W0BfY4lqtc0SzBUDc2BHGU-ng?e=1MfAUT) |
| IMU | [Link](https://connecthkuhk-my.sharepoint.com/:u:/g/personal/chenpyhk_connect_hku_hk/Ecnz55Z-8U5AlXVBo1QmPtMBHybe4OkjD25f_ZzWg4pIUw?e=EuQ8PM) |

### Checkerboard files

| File | Download |
|---|---|
| Checkerboard for Event / Industrial cameras | [Link](https://connecthkuhk-my.sharepoint.com/:u:/g/personal/chenpyhk_connect_hku_hk/EW1Wl8YIbUlGgFusgDteaB4BDgI-op1kEYay9unWViY4QA?e=XCeqQN) |
| Checkerboard for Infrared camera | [Link](https://connecthkuhk-my.sharepoint.com/:u:/g/personal/chenpyhk_connect_hku_hk/Eb-P7J4gEshEtsCWYBY5-pIBmNTd1wfXaFNaAYNsfbRtYw?e=yS9gPs) |
| DXF file of infrared checkerboard | [Link](https://connecthkuhk-my.sharepoint.com/:u:/g/personal/chenpyhk_connect_hku_hk/EeUN1jFa_05MpMwc2bRXLuIBkVj7ia0T5YqRwXziFWgRHQ?e=CcHgLE) |

---

## 1. Time Synchronization

A **Precision Time Protocol (PTP)** device is used to synchronise the clocks of all data-collection devices across the sensor network. PTP ensures time accuracy within nanoseconds. The synchronisation device acquires the NMEA output and pulse-per-second (PPS) signal from a **u-blox M8T GNSS receiver** to align the ROS time of the onboard computers with GPS time, enabling cameras, LiDAR, and IMU to record timestamps based on the synchronised GPS time.

### Event camera inter-synchronisation

To synchronise multiple event cameras, the **DAVIS346** on the rightmost side is configured as the **master device** and transmits trigger-signal pulses to the remaining slave event cameras sequentially from left to right via external cables (the "sync connectors" feature).

Connector types used:
- **Output (male):** HiRose HR10A-7R-4P
- **Input (female):** HiRose HR10A-7R-4S
- Mating cable connectors: HR10A-7P-4S (female) and HR10A-7P-4P (male)

> ⚠️ To keep full electrical isolation between cameras, the cable should **not** be shielded (or if shielded, the shield must not connect both ends). Input signals: 3.3 V or 5 V (depending on VDD_IN); output signals: 5 V.

Four event cameras (two DAVIS346 + two DVXplorer) are connected via this sync-connector chain. The original inivation ROS driver has been replaced with a [custom driver](https://github.com/arclab-hku/Event_based_VO-VIO-SLAM/tree/main/driver_code/dv-ros-master). Key ROS parameters for synchronisation:

```xml
<!-- List of cameras connected via synchronisation cable -->
<rosparam param="syncDevices">["series number of your event camera"]</rosparam>

<!-- Do not publish data until synchronisation is complete -->
<param name="waitForSync" value="true"/>
```

The [launch file](https://github.com/arclab-hku/Event_based_VO-VIO-SLAM/tree/main/driver_code/dv-ros-master/dv_ros_visualization/launch) uses one event camera as **master** while the other three wait in the list, identified by serial number to avoid mismatches.

### Cross-computer synchronisation verification

After synchronising clock cycles between two onboard computers, both the DAVIS346 (computer A, 20 Hz) and the industrial camera (computer B, 20 Hz) were pointed at a stopwatch. Images with the same ROS timestamps were compared visually; the time difference was consistently **within 10 ms**, which matches expectations.

---

## 2. Sensors Calibration

### 2.1. IMU Calibration

The IMU is placed on a level surface for **three hours** while raw measurements are recorded. The [Kalibr](https://github.com/ethz-asl/kalibr) toolbox is then used to calibrate **random walk** and **Gaussian white noise** parameters.

### 2.2. Industrial Camera Calibration

The sensor platform is moved against a **9 × 7 checkerboard** along the XYZ-axes while RGB images and IMU data are collected. Intrinsic calibration of industrial cameras is performed with **Kalibr**, adopting:
- Camera model: **Pinhole**
- Distortion model: **Radial-Tangential**

### 2.3. Event Camera Calibration

- **DAVIS346** produces fixed-rate frames → standard image-based calibration with Kalibr.
- **DVXplorer** produces only asynchronous event streams → [E2Calib](https://github.com/uzh-rpg/e2calib) is used to reconstruct images from event streams, after which Kalibr performs intrinsic calibration on the reconstructed checkerboard images.

### 2.4. Infrared Camera Calibration

Infrared cameras capture temperature rather than intensity, so a **custom 9 × 7 checkerboard** was designed:
- Checkerboard intervals are affixed with **aluminium material**.
- A **heating plate** raises the checkerboard temperature.
- Because aluminium dissipates heat faster than the surrounding plastic, a temperature contrast emerges, allowing the infrared camera to clearly capture the lattice pattern.

With the resulting thermal checkerboard image, intrinsic calibration is performed using **Kalibr**.

### 2.5. Camera–IMU Extrinsic Calibration

After completing intrinsic calibration, the full sensor suite is moved in front of checkerboards along all **XYZ-RPY** axes while data are collected simultaneously. The **extrinsic transformation** and **temporal offset** between all cameras and the IMU are then estimated using Kalibr.

### 2.6. LiDAR–IMU Calibration

[LI-Init](https://github.com/hku-mars/LiDAR_IMU_Init) is used for temporal and spatial calibration of the mechanical LiDAR and IMU **without** checkerboards or additional devices. The device is rotated and translated around the XYZ-axes to ensure sufficient excitation until data accumulation is complete, yielding the extrinsic transformation between LiDAR and IMU.

---

## Citation

If you use this dataset in an academic context, please cite:

```bibtex
@article{chen2023ecmd,
  author    = {P. Chen and W. Guan and F. Huang and Y. Zhong and W. Wen and L. Hsu and P. Lu},
  title     = {ECMD: An Event-Centric Multisensory Driving Dataset for SLAM},
  journal   = {IEEE Transactions on Intelligent Vehicles},
  volume    = {9},
  number    = {1},
  pages     = {407--416},
  year      = {2023}
}
```

---

© 2023 Adaptive Robotics Controls Lab (ArcLab), The University of Hong Kong. All rights reserved.