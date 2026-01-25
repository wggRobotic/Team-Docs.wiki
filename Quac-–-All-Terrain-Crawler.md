# For the software repository, click [here](https://github.com/wggRobotic/quac)

# About

## Introduction

QUAC (**QU**ad-wheel **A**ll-terrain **C**rawler) is a compact and robust four-wheel rescue robot designed for rough terrain and autonomous operations in the [RoboCup RMRC league](https://github.com/wggRobotic/Team-Docs/wiki/Competitions#robocup---rapidly-manufactured-robot-challenge).

QUAC is intended to be robust, easy-to-maintain robot for students: mechanics, electronics and software can be accessed and modified easily and quickly, making it ideal for experimenting with new drive concepts, sensor setups and autonomous navigation strategies.

https://github.com/user-attachments/assets/d6883b0b-e545-47df-a6aa-70b057763b31

## Goals and Requirements
We started working on this robot to participate in the RMRC League of the 2026 Robocup in Incheon, South Korea. The obstacle courses include the following challenges
 - driving through and over the terrain (obviously)
 - gripping and moving certain elements
 - pressing buttons
 - creating a map of the area
 - scanning qrcodes
 - detecting sources of heat
 - detecting sources of magnetic fields
 - recognizing hazmat signs

Further more, everything done autonomous would give quadruple the points, which quickly became our main focus.

## Designing Process

Because autonomous conquering of the parkour was the main goal, we all agreed that we'll design the robot around that. A "complicated" robot design like for our [N10](https://github.com/wggRobotic/Team-Docs/wiki/N10-%E2%80%93-RMRC-Rover) on the one hand would make it difficult to model and to know, where each movable component is currently, but we also had a massive pool of potential error sources each time we encountered one. That's why we decided on a simple structure with 4 wheels, which are fixed to the robots's chassis.

All parts are designed and assembled in Autodesk Fusion CAD Software. 

![Crawler_cad](https://github.com/user-attachments/assets/bb323e08-f58d-4497-82e3-83ba6895eac4)

# Structure
## Chassis
### Materials
Our chassis is made out of
 - 3d printed parts printed by our 3d Printer
 - Aluminum profiles bought of the Internet
 - thin wooden plates cut by our laser cutter
## Wheels
### Material
The  wheel tires are a combination of
 - a tire insert 3d printed from TPU with a certain infill
 - an outer tire profile out of poured silicone

This allows for extra suspension and grip on the driving terain

## Arm



# Hardware
## Central computer
Since one of the goals for the robot is it navigating and interacting with its surroundings autonomously, we decided to upgrade from our Raspberry Pi 5 to a [Jetson Orin Nano Developer Kit ](https://www.nvidia.com/en-us/autonomous-machines/embedded-systems/jetson-orin/nano-super-developer-kit/). 
## Battery Pack
Custom built 20V-22V Battery Pack
## Power distrubution

## Wheel Motors
## Robotic arm
## Sensors
### Lidar

### Video / Depth

### Thermal camera

# Software
All software related to this robot can be found [here](https://github.com/wggRobotic/quac)
## Architecture
For easy (network) communication between different components, we use the [Robot Operating System 2 (ROS2)](https://docs.ros.org/en/jazzy/index.html) for everything except (depth) image transmission for performance reasons

## Back end (robot)
The robot's computer itself runs software for sensor data (Video, Lidar data) and hardware control.

The driving wheels and arm servos are implemented as ros2_control hardware interfaces for a diff_drive_controller and joint_trajectory_controller respectively.

The lidar's scan results published by [Slamtec's programm](https://github.com/Slamtec/rplidar_ros/tree/ros2) for exactly that

Finally, the cameras' video streams are transmitted via GStreamer for optimal performance

## Front end (remote machine)
The remote machine runs software for visualization, processing the sensor data, autonomous driving, generating maps and sending velocity commands to the robot

### Visualization
The Robots state and Sensor Information is visualized in rviz2
![rviz2](https://github.com/user-attachments/assets/6f2811e2-7e68-4478-aa4c-178c25cfb60a)

## Simulation
The Robot can be simulated in Gazebo, although we currently have issues getting the wheel friction right right
![gazebo](https://github.com/user-attachments/assets/0052a129-563a-4f50-8765-5cd5b04ac660)


# Part List

| Part | Quantiy | Buy Link |
|----------|----------|----------|
| Nvidia Jetson orin nano developer kit | 1  | https://www.berrybase.de/nvidia-jetson-orin-nano-developer-kit-8gb  |
| Waveshare DDSM115 Hub Motor | 4  | https://www.waveshare.com/ddsm115.htm  |
| Waveshare ST3215 Servo | 3  | https://www.waveshare.com/product/robotics/motors-servos/servos/st3215-servo.htm  |
| Waveshare Serial Bus Servo Driver Board | 1 | https://www.waveshare.com/product/bus-servo-adapter-a.htm |
| Waveshare Industrial USB TO RS485 Bidirectional Converter | 1 | https://www.waveshare.com/product/usb-to-rs485-b.htm |
| Matek BEC PRO | 2 | https://www.premium-modellbau.de/matek-bec-pro-12s-9-55v-zu-5v/8v/12v-einstellbar-bec12s-pro |
| Slamtec RPLIDAR A2M8 | 1 | ? |
| Intel RealSense D435 | 2 | ? |








 



