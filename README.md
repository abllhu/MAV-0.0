# MAV ROS2 Differential Drive Robot

This project is a complete ROS2-based simulation and control system for a differential drive robot (MAV).  
It focuses on control, state estimation, and sensor fusion using custom implementations and ROS2 tools.

---

## Project Overview

The system is divided into three main packages:

### 1. mav_description
- Robot URDF/Xacro model
- Gazebo simulation setup
- ROS2 Control integration
- RViz visualization launch files

---

### 2. mav_controller
- Differential drive kinematics model
- Inverse kinematics for wheel control
- Custom odometry estimation (no external odom libraries)
- Noisy controller for simulating real encoder noise
- Joystick (PS4) teleoperation support

---

### 3. mav_localization
- Extended Kalman Filter (EKF) using `robot_localization`
- Custom Kalman Filter for angular Z estimation
- IMU + encoder fusion
- Comparison between raw, noisy, and filtered odometry

---

## Sensor Fusion Results

### Custom Kalman Filter Output
This shows the manually implemented filter for angular stability:

![Kalman Filter](docs/images/kalman.png)

---

### EKF using robot_localization
This shows the fused odometry from IMU + wheel encoders:

![EKF Result](docs/images/ekf.png)

---

## Key Features

- Full ROS2 simulation pipeline
- Custom kinematics and odometry implementation
- Noise injection for realistic encoder behavior
- EKF-based localization using ROS2 standard package
- Performance comparison between custom filter and EKF

---

## Goal of the Project

The goal is to understand:
- Mobile robot kinematics
- Odometry estimation errors
- Sensor fusion techniques
- Practical EKF implementation in ROS2

---

## Author
Abdalluh
