# Elder Assistive Mobile Robot (Autonomous Navigation & Care)

![ROS 2](https://img.shields.io/badge/ROS2-Foxy-22314E?style=for-the-badge&logo=ros&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-NVIDIA_Jetson_Nano-76B900?style=for-the-badge&logo=nvidia&logoColor=white)
![Sensor Fusion](https://img.shields.io/badge/Sensor_Fusion-EKF-orange?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

## 📖 Project Summary
As the **Software Lead** on a nine-person team, I architected the complete software stack for a high-precision autonomous mobile robot designed to assist the elderly. The robot is engineered to navigate complex home environments to deliver medication, monitor safety, and provide a stable platform for future assistive applications.

The core technical achievement of this project was a custom **multi-sensor fusion pipeline** (LiDAR + IMU + HTC Vive Tracker) that reduced localization drift by **76%** and achieved a dynamic tracking accuracy of **< 2.5 cm**. This project served as the robust experimental platform that led to my subsequent research on *Modified Global Path Planning Algorithms*.



---

## 🏗️ System Architecture

The robot operates on an **NVIDIA Jetson Nano** using a Mecanum wheel configuration for omnidirectional movement. My role focused on the "brain" of the robot, specifically:

### 1. High-Precision Localization (The Core Innovation)
Standard odometry and LiDAR matching are prone to drift over time. I engineered a robust solution using an **Extended Kalman Filter (EKF)**:
* **RPLIDAR A1:** Provides real-time 2D mapping data.
* **HTC Vive Tracker:** Integrated as a "Global Truth" source, providing sub-millimeter absolute positioning to correct accumulated drift.
* **IMU (MPU6050) & Encoders:** Provide high-frequency motion data for dead reckoning between global updates.



### 2. Navigation & Control
* **SLAM:** Implemented **Google Cartographer** to generate high-resolution maps (5cm resolution) with robust loop closure.
* **Planning:** Configured the **Nav2** stack for dynamic obstacle avoidance and path planning.
* **Hardware Interface:** Custom Python nodes to translate velocity commands into PWM signals for the Mecanum drive.

---

## 📂 Repository Structure

The codebase is organized into modular workspaces handling specific robot subsystems.

```bash
Elder-Assistive-Mobile-Robot/
├── codes/                     # Low-level motor testing scripts
│   └── codes/
│       ├── motor.py           # Basic motor actuation logic
│       └── motor_direction.py # Directional control testing
├── nav2_ws/                   # Navigation Stack Configuration workspace
│   └── nav2_ws/src/nav2_config/maps/
│       ├── map.pgm            # Generated Occupancy Grid
│       └── map.yaml           # Map Metadata
└── ros2_ws/                   # Main Robot Software Workspace
    └── ros2_ws/src/
        ├── mec_bringup/       # System-wide launch files
        ├── mec_description/   # URDF, Xacro, and STLs (Meshes)
        ├── mec_nav/           # Nav2 params & EKF configuration
        ├── mec_slam/          # Cartographer SLAM configuration (.lua)
        ├── motor_working/     # Active motor control & Odometry scripts
        │   └── scripts/
        │       ├── encoder_odom.py  # Calculates odometry from encoders
        │       ├── imu_correct.py   # IMU data filtering
        │       └── direc_pub.py     # Direction publishing
        ├── ros2_mpu6050_driver/ # IMU Driver
        └── sllidar_ros2/      # RPLIDAR Driver
