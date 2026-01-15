# Micro-ROS CCU Communication

This document details the communication interface between the ROS2 Host Computer and the STM32 CCU (Lower Computer) via Micro-ROS.

## 1. Overview

The STM32 CCU acts as the low-level controller for the robot, managing power, motors, and sensors. It communicates with the ROS2 graph using the Micro-ROS Agent.

## 2. Connection Method

To establish the link, you must run the `micro_ros_agent` on the Host Computer.

### Prerequisites
*   **ROS2 Humble** installed and sourced.
*   **Micro-ROS Agent** package built in the workspace.
*   **Hardware**: STM32 CCU connected via USB.

### Connection Steps (Please do it in docker)

1.  **Check Device**:
    Confirm the STM32 board is detected (usually `/dev/ttyACM0`).
    ```bash
    ls /dev/ttyACM*
    ```

2.  **Run Agent**:
    Launch the agent using the Serial transport.
    ```bash
    ros2 run micro_ros_agent micro_ros_agent serial --dev /dev/ttyACM0
    ```
    *Successful connection will show the agent establishing a session with the client.*
