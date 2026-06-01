# ROS2 Mobile Robot with 2-DOF Manipulator Arm

## Overview

This project implements a complete mobile robotic platform using **ROS2 Jazzy**, **Gazebo Sim**, and **RViz2**.

The robot consists of a differential-drive mobile base equipped with a camera sensor and a 2-DOF robotic manipulator arm. The system is fully modeled using modular Xacro files and can be visualized in RViz or simulated in Gazebo.

---

## Features

### Mobile Platform

* Differential drive mobile base
* Wheel kinematics
* Gazebo simulation support

### Robotic Manipulator

* 2 Revolute joints
* Forearm and hand links
* Joint position control

### Sensors

* RGB Camera
* Camera image publishing
* Camera information publishing

### Simulation

* Gazebo Sim integration
* Custom simulation world
* Physics-based robot behavior

### Visualization

* RViz2 visualization
* TF tree visualization
* Joint state visualization

### ROS2 Integration

* Robot State Publisher
* Joint State Publisher
* ROS-Gazebo Bridge
* Modular launch system

---

## Project Structure

```text
my_robot_description
│
├── urdf
│   ├── my_robot.urdf.xacro
│   ├── mobile_data.xacro
│   ├── arm.xacro
│   ├── camera.xacro
│   ├── common_properties.xacro
│   ├── mobile_base_gazebo.xacro
│   ├── arm_gazebo.xacro
│   └── standalone_arm.urdf.xacro
│
├── rviz
│   └── urdf_config.rviz
│
└── launch
    └── display.launch.xml


my_robot_bringup
│
├── launch
│   └── my_robot_gazebo.launch.xml
│
├── config
│   └── gazebo_bridge.yaml
│
└── worlds
    └── test_world.sdf
```

---

## Technologies Used

* ROS2 Jazzy
* Gazebo Sim
* RViz2
* URDF
* Xacro
* TF2
* ros_gz_sim
* ros_gz_bridge

---

## Build

```bash
cd ~/ros2_ws2

colcon build --symlink-install

source install/setup.bash
```

---

## Launch RViz Visualization

```bash
ros2 launch my_robot_description display.launch.xml
```

This launch file starts:

* Robot State Publisher
* Joint State Publisher GUI
* RViz2

---

## Launch Gazebo Simulation

```bash
ros2 launch my_robot_bringup my_robot_gazebo.launch.xml
```

This launch file starts:

* Gazebo Sim
* Robot State Publisher
* ROS-Gazebo Bridge
* Robot Spawning
* RViz2

