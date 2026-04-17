# Autonomous Navigation & Obstacle Avoidance Robotics System

*ROS2-based autonomous rover with GPS pathfinding and obstacle avoidance.*

# 1. Project Overview

Designed and developed the software intelligence for a differential-drive robot. Enabled autonomous GPS waypoint navigation and multi-modal obstacle detection (LiDAR + computer vision).

# 2. System Architecture & Tech Stack

Middleware: ROS2 (Humble) for asynchronous node communication and sensor data routing.

Perception: YOLOv8n via OpenCV for computer vision and LiDAR for reactive obstacle avoidance.

Navigation: implemented Stanley control law to minimize heading and cross-track error during trajectory tracking.

Localization & Sensor Fusion: engineered a node to process NMEA-0183 sentences into ENU (East-North-Up) coordinates using a reference geodetic base.

Firmware & Kinematics: custom C++/Arduino stack utilizing differential drive kinematics to translate high-level velocity vectors into independent motor PWM signals.

Observability & UX: custom ANSI-styled diagnostic UI for high visibility field testing and real time digital twin visualization in Rviz2.

Systems & Automation: Linux udev rules for persistent hardware mapping and Shell Scripting (xterm) for automated system deployment.

# 3. Engineering Solutions

## Logic-Based Safety Protocol

Developed a safety layer where robot dynamically halts navigation if the YOLO-detected bounding boxes exceed a certain spatial threshold, resuming only when the path is verified clear.

## Diagnostic Terminal UX
To improve field-testing efficiency, engineered a custom Python-based logging system using ANSI styling to provide high-visibility status reports (Terminal boxes/colors). This reduced debugging time during daily system launch.

## Real-Time Offset Visualization
Integrated GPS coordinates into Rviz to visualize the path and the robot's real-time offset from the predefined path, allowing for rapid debugging.