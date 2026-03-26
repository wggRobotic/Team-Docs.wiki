<img width="45%" alt="crawler" src="https://github.com/user-attachments/assets/ebefe878-8e80-49b0-a117-7915ed13edad" />
<img width="40%" alt="crawler-technical-drawing" src="https://github.com/user-attachments/assets/7ada250f-c631-41d3-bf23-b7cb9d6ace59" />

## Introduction

QUAC (**QU**ad-wheel **A**ll-terrain **C**rawler) is a compact and robust four-wheel rescue robot designed for rough terrain and autonomous operations in the [RoboCup RMRC league](https://github.com/wggRobotic/Team-Docs/wiki/Competitions#robocup---rapidly-manufactured-robot-challenge).

QUAC is meant to easily maintainable for students: mechanics, electronics and software can be accessed and modified easily and quickly, making it ideal for experimenting with new drive concepts, sensor setups and autonomous navigation strategies.

With this robot, we will participate **RoboCup 2026 Incheon**. However, the robot is still under development, so further changes may be made.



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

<img width="70%" alt="crawler_pp" src="https://github.com/user-attachments/assets/9030c91f-5fdc-42fd-a2da-3f830a40f35d" />


## Designing Process

Because autonomous conquering of the parkour was the main goal, we all agreed that we'll design the robot around that. A "complicated" robot design like for our [N10](https://github.com/wggRobotic/Team-Docs/wiki/N10-%E2%80%93-RMRC-Rover) on the one hand would make it difficult to model and to know, where each movable component is currently, but we also had a massive pool of potential error sources each time we encountered one. That's why we decided on a simple structure with 4 wheels, which are fixed to the robots's chassis.

All parts are designed and assembled in Autodesk Fusion CAD Software. CAD-files can be found [here](https://github.com/wggRobotic/CAD-Files-QUAC).

<img src="https://github.com/user-attachments/assets/bb323e08-f58d-4497-82e3-83ba6895eac4" width="45%">
<img src="https://github.com/user-attachments/assets/f8df1242-3aa4-4a34-b4a5-b39910a5e8c2" width="50%">

# Structure
## Chassis

<img src="https://github.com/user-attachments/assets/7416278d-e942-4690-bb34-0c74357a10f9" width="50%">


Our chassis is made out of

 - 3d printed parts printed by our 3d Printer
 - Aluminum profiles bought of the Internet
 - thin wooden plates cut by our laser cutter for prototyping
## Wheels
Grip is a critical requirement for our driving performance, but since there are no commercially available tires that fit our motors [DDSM115 hub motors](https://github.com/wggRobotic/Team-Docs/wiki/Quac-%E2%80%93-All-Terrain-Crawler#wheel-motors) , we had to develop our own custom solution.

Our current design uses the [Absima 1:10 Universal-Offroad Räderset](https://github.com/wggRobotic/Team-Docs/wiki/Quac-%E2%80%93-All-Terrain-Crawler#wheel-motors) wheel tires with a rim designed by us

<img alt="reifen" src="https://github.com/user-attachments/assets/beb7e121-d085-46f5-be03-505121daaa79" width="20%">
<br>
<br>

Here are some other configurations we've tried before. 

<img src="https://github.com/user-attachments/assets/5bd4da99-4276-465a-abb8-3939b67bc06f" width="20%">
<img src="https://github.com/user-attachments/assets/be708d55-bc29-4622-af43-195e2a1f61c7" width="20%">
<img src="https://github.com/user-attachments/assets/c3123530-9f42-476d-b6f3-ce33e60f5345" width="20%"> 

The first one specifically consists of:
- a 3D-printed TPU tire insert with adjustable infill, allowing us to fine-tune flexibility and damping
- an outer tire layer made from poured silicone, providing enhanced traction on various terrains



## Arm

Our simple robotic arm serves two purposes:
 
**1. Dexterity**<br>
For dexterity-involving tasks our arm is equipped with a gripper which can both press buttons (while closed) and grab objects with diameters up to 8cm. 

**2. Camera agility**<br>
With our arm and the two servos comes the possibility to change the camera angle vertically. This allows us to gather more information through video, e.g. to inspect QR-Codes from other perspectives. 


<img src="https://github.com/user-attachments/assets/83e65d95-9580-4a71-a188-91c5c308f598" width="30%">


# Hardware

## Circuit 
The hardware of our robot is wired as presented here:
<img alt="quac_circuit" src="https://github.com/user-attachments/assets/071bb2e9-490f-49e9-a7be-722e1d952da2" />

## Central computer

Since one of the goals for the robot is it navigating and interacting with its surroundings autonomously, we decided to upgrade from our Raspberry Pi 5 to a [Jetson Orin Nano Developer Kit ](https://www.nvidia.com/en-us/autonomous-machines/embedded-systems/jetson-orin/nano-super-developer-kit/). 

## Power Management
We use a custom built 21V Battery Pack (NiMH), which the connects at a voltage of 
- 21V directly to the wheel motors
- 12V (BEC) to the jetson
- 12V (BEC) to the arm servo board

For better cable management we designed our own PCB:
<img width="80%" alt="crawler_platine" src="https://github.com/user-attachments/assets/f2e36fa1-0485-4fb0-8407-2bb2f760a1b8" />

## Wheel Motors
We use the Waveshare [DDSM115 hub motors](https://github.com/wggRobotic/Team-Docs/wiki/Quac-%E2%80%93-All-Terrain-Crawler#part-list) because of their
- compact design, no extra motor controllers needed
- high weight -> low center of mass (whole robot)
- high torque / quick braking <br> 

They are controlled via RS485 bus

<img width="40%" alt="waveshare ddsm115" src="https://github.com/user-attachments/assets/db67ce3c-98ce-4eeb-9ac3-90a30ea6d448" />

## Robotic arm

The actuators of our arm are three Waveshare [ST3215 servos](https://github.com/wggRobotic/Team-Docs/wiki/Quac-%E2%80%93-All-Terrain-Crawler#part-list); two for vertically angle movement, one to open/close the gripper. These can be Daisy chained together, so only one cable actually needs to come down the arm. The servos can be controlled via position or velocity and have encoders for feedback. One [camera](https://github.com/wggRobotic/Team-Docs/wiki/Quac-%E2%80%93-All-Terrain-Crawler#sensors) is mounted to the arm, as well as a [thermal camera](https://github.com/wggRobotic/Team-Docs/wiki/Quac-%E2%80%93-All-Terrain-Crawler#sensors) and a [magnetic field sensor](https://github.com/wggRobotic/Team-Docs/wiki/Quac-%E2%80%93-All-Terrain-Crawler#sensors).

<img width="122" height="122" alt="image" src="https://github.com/user-attachments/assets/52093036-b20d-4ce4-8e06-54dfe82c45e4" />



## Sensors
### Video / Depth
We use two [Intel RealSense D435](https://github.com/wggRobotic/Team-Docs/wiki/Quac-%E2%80%93-All-Terrain-Crawler#part-list) cameras, one mounted to the robotic arm facing forward and one behind the lidar facing backwards. These can stream both video and depth in 640x480 at 30fps. They are connected to the jetson via USB-C to USB-A cables.
### Lidar
- [RPLIDAR A2M8](https://github.com/wggRobotic/Team-Docs/wiki/Quac-%E2%80%93-All-Terrain-Crawler#part-list)
### Thermal camera
- [Waveshare MLX90640](https://github.com/wggRobotic/Team-Docs/wiki/Quac-%E2%80%93-All-Terrain-Crawler#part-list)
### Magnetic field sensor
We are currently using the [Adafruit TLV493D](https://github.com/wggRobotic/Team-Docs/wiki/Quac-%E2%80%93-All-Terrain-Crawler#part-list) for magnetic field detection. 
### IMU
Our IMU [Adafruit-lsm6dsox-lis3mdl-imu](https://github.com/wggRobotic/Team-Docs/wiki/Quac-%E2%80%93-All-Terrain-Crawler#part-list) provides data such as
- Accelerometer
- Gyroscope 

# Software
All software related to this robot can be found [here](https://github.com/wggRobotic/quac)
## Architecture
![Crawler drawio](https://github.com/user-attachments/assets/c5f3952b-98b5-4bf1-9817-21871ec05e99)

For easy (network) communication between different components, we use the [Robot Operating System 2 (ROS2)](https://docs.ros.org/en/jazzy/index.html) for everything except (depth) image transmission for performance reasons. To manage this ecosystem, we have adopted [Docker](https://www.docker.com/) for containerization. This move has effectively eliminated dependency conflicts through isolated environments and significantly streamlined our workflow, making the deployment of new development setups faster and more reliable than ever.

## Back end (robot)
The robot's computer itself runs software for sensor data (Video, Lidar data) and hardware control.

The driving wheels and arm servos are implemented as ros2_control hardware interfaces for a diff_drive_controller and joint_trajectory_controller respectively. 
To control our gripper and robot arm in Cartesian space, we employ [inverse kinematics](https://github.com/wggRobotic/ros2-quac-inverse-kinematics) based on trigonometry. This allows us to calculate the necessary servo angles to reach any desired target position accurately.

The lidar's scan results are published by [Slamtec's rplidar_ros node](https://github.com/Slamtec/rplidar_ros/tree/ros2)


### Video Pipeline
After the frames are received with the [RealSense SDK 2.0](https://github.com/realsenseai/librealsense), they are fed into a [GStreamer](https://gstreamer.freedesktop.org/) pipeline for processing via appsrc. One branch of the pipeline then undergoes H.264 compression and is then streamed with an UDP Multicast server. The other branches of both pipelines are combind into one with nvstreammux, before nvinfer run object detection on it. The results are the retreived via appsink.

### Object detection
We detect foam cylinders and hazmat signs with custom yolo model we trained with [ultralytics](https://docs.ultralytics.com/modes/train/#multi-gpu-training). The version is mostly important for performance, not for compatibility (at least for the newer ones). These are run in [NVIDIA DeepStream](https://catalog.ngc.nvidia.com/orgs/nvidia/collections/deepstream_sdk) with the [ultralytics yolo integration](https://docs.ultralytics.com/guides/deepstream-nvidia-jetson/) with TensorRT

#### Hazmat signs (defined [here](https://rrl.robocup.org/forms-guides-labels/))
- Model: YOLO26n
- Dataset: https://universe.roboflow.com/kauil/hazmat-h6fgb/dataset/16

#### Foam cylinders
- Model: YOLO11n
- Dataset: created by us

Other Links:
https://docs.nvidia.com/metropolis/deepstream/5.0DP/DeepStream_32_2019/index.html#page/DeepStream_Development_Guide/deepstream_app_config.3.2.html#wwpID0E0XB0HA

### Autonomy
For autonomous navigation, we leverage the ROS2 [Nav2](https://docs.nav2.org/) stack, while our approach to autonomous grasping involves a multi-stage pipeline: we use a YOLO model for real-time target detection, followed by a PID controller to precisely guide the end-effector toward the object.

## Front end (remote machine)
The remote machine runs software for visualization, processing the sensor data, autonomous driving, generating maps and sending velocity commands to the robot

### Teleoperation
For teleoperated driving, we developed our own custom interface called [guiniverse](https://github.com/wggRobotic/guiniverse). Built on the [Dear ImGui](https://github.com/ocornut/imgui) framework, this GUI provides a lightweight and responsive control center, allowing for real-time monitoring and manual intervention whenever autonomous navigation is not required.

### Visualization
The Robots state and Sensor Information is visualized in rviz2


![rviz2](https://github.com/user-attachments/assets/a74ec733-44ae-4e76-8566-e7506082d8e9)

## Simulation
The Robot can be simulated in Gazebo, although we currently have issues getting the wheel friction right. Nevertheless, it proved really helpful for testing if most of our software actually works together. 

![gazebo](https://github.com/user-attachments/assets/c310d912-bc0b-4766-ad25-d55ab380d84b)


# Part List

| Part | Quantiy | Buy Link | Price (€) | total (€) |
|----------|----------|-----------|----------|----------|
| Nvidia Jetson orin nano developer kit, 8GB | 1  | https://www.berrybase.de/nvidia-jetson-orin-nano-developer-kit-8gb  | 319 (sponsored) | - |
| Waveshare DDSM115 Hub Motor | 2  | https://www.waveshare.com/ddsm115.htm  | 64,9 | 129,8 |
| Waveshare DDSM115 Hub Motor | 4  | https://www.waveshare.com/ddsm115.htm  | 64,9 | 259,6 |
| Waveshare DDSM115 Hub Motor | 4  | https://www.waveshare.com/ddsm115.htm  | 59,9 | 239,6 |
| Waveshare ST3215 Servo | 6  | https://www.waveshare.com/product/robotics/motors-servos/servos/st3215-servo.htm  | 27,9 | 167,4 |
| Waveshare ST3215 Servo | 2  | https://www.waveshare.com/product/robotics/motors-servos/servos/st3215-servo.htm  | 24,9 | 49,8 |
| Waveshare ST3215 Servo | 2  | https://www.waveshare.com/product/robotics/motors-servos/servos/st3215-servo.htm  | 24 | 48 |
| Waveshare Serial Bus Servo Driver Board | 1 | https://www.waveshare.com/product/bus-servo-adapter-a.htm | 5 |  5 |
| Waveshare Industrial USB TO RS485 Bidirectional Converter | 1 | https://www.waveshare.com/product/usb-to-rs485-b.htm | 8 | 8 |
| Matek BEC PRO 12s | 2 | https://www.premium-modellbau.de/matek-bec-pro-12s-9-55v-zu-5v/8v/12v-einstellbar-bec12s-pro | 25,9 | 51,8 |
| Slamtec RPLIDAR A2M8 | 1 | https://www.amazon.de/-/en/Slamtec-Scanning-Obstacle-Avoidance-Navigation/dp/B07T8XHJ9X?th=1&psc=1 | 279 | 279|
| Intel RealSense D435 | 2 | https://www.mybotshop.de/Intel-RealSense-Depth-Camera-D435-Camera-Only_1 | 420 | 840 |
| Waveshare Aluminium Case for Jetson Orin | 1 | https://www.reichelt.de/de/de/shop/produkt/gehaeuse_fuer_jetson_nano_schwarz-313541?PROVID=2788&gad_source=1&gad_campaignid=18342381572&gbraid=0AAAAADwnxtYpkmSHTEdkYYmf0_XpmuU0R&gclid=Cj0KCQjwsdnNBhC4ARIsAA_3heh-TzISTKk2Ih7fdYkMHRbxLYN_hgW7ROHvy7vyn3whqkVFrPTvhQIaApLhEALw_wcB | 25 (sponsored) | - |
| Raspberry Pi 5 8GB | 1 | https://www.berrybase.de/raspberry-pi-5-8gb-ram | 81,9 | 81,9 |
| Raspberry Pi 5-Kühler | 1 | https://www.berrybase.de/raspberry-pi-active-cooler-luefter-fuer-raspberry-pi-5 | 5,8 | 5,8 | 
| Waveshare Gripper | 1 | https://www.berrybase.de/waveshare-gripper-a-roboter-greifer-mit-st3215-bus-servo-0-80mm-greifweite-ttl-9-12-6v | 54,9 | 54,9 |
| Waveshare DDSM115 - Motorcontroller Board | 1 | https://www.berrybase.de/en/waveshare-ddsm-hub-motor-driver-board-esp32-fuer-ddsm-nabenmotoren-uart-type-c-2.4g-wifi-12-28v?srsltid=AfmBOooLsVJC24T4m4r0wj4HU_VNcJRu1r1xJas_3-GT5kxwa9dqGYAk | 25,9 | 25,9 | 
| Waveshare UGV Aufhängungsmodul | 4 | https://www.berrybase.de/waveshare-ugv-aufhaengungsmodul-fuer-mobile-roboter-kompakte-federung-7-5kg-traglast?srsltid=AfmBOopN1TERihBx0NYU-BOC5tntAVp4ea9OsHyye_1u12ZuOeIkRDSY | 34,9 | 139,6 |
| Conrad - Reifen | 2 | https://www.conrad.de/de/p/absima-1-10-universal-offroad-raederset-schwarz-2-stueck-3404458.html?searchType=SearchRedirect | 39,05 | 39,05 |
| Conrad - Kleinteile | 1 | https://www.conrad.de/de/o/kleinteile-sortimente-1514011.html?refresh=true | 21,54 | 21,54 |
| Reichelt - Kleinteile | 1 | https://www.reichelt.de/de/de/shop/kategorie/bauelemente-2875 | 10,70 | 10,7 |
| Febrotec Federn | 1 | https://de.rubix.com/de/febrotec-federn/c-7206 | 54,62 | 54,62 |
| BBDINO Flüssigsilikon-Kautschuk | 1 | https://www.amazon.de/BBDINO-Fl%C3%BCssigsilikon-Kautschuk-Formherstellungssilikon-1100g-Formsilikon/dp/B0DN68VPFJ?th=1 | 27,97 | 27,97 |
| Siraya Tech Flex TPU Air | 1 | https://www.3dprima.com/de/filament-resin/hersteller/siraya-tech/siraya-tech-tpu-air_32752_17676 | 39,7 | 39,7 |
| SSD für den Jetson | 1 | https://de.aliexpress.com/i/33046387409.html | 25,99 | 25,99 |
| Adafruit-lsm6dsox-lis3mdl-imu | 1 | https://www.adafruit.com/product/4517?srsltid=AfmBOorXIfVJrmChdCS0vXRmOUXvFaiQ-IubVWnwsR_E1eizSFsx-Cxy | 21,95 | 21,95 |
| Hall sensor KY-035 | 1 |https://www.az-delivery.de/products/copy-of-hall-sensor-modul-analog?srsltid=AfmBOopLQ1Kp87HbbisZb0EV4HktuJrl_mdSntgn1pjo01PtCtisHkoO | 4,5 | 4,5 |
| Schrauben divers | 1 | | 29,4 | 29,4 |
| Alu-Profile | 1 | | 24,21 | 24,21 |
| Schrauben divers | 1 | | 16,93 | 16,93 |
| Baumaterial - Pacours Elemente | 1 | | 63,06 | 63,06 |
| Waveshare ST3025 Servo | 1 | | 89,85 | 89,85 |
| Adafruit Tlv493d  | 1 | | 12,98 | 12,98 |
| Adafruit Qwiic/Stemma QT 5 Port Hub | 1 | | 9,99 | 9,99 |
| 12C Qwiic Stemma QT Kabel-Kit | 1 | | 10,99 | 10,99 |
| PCB (JLCPCB) | 1 | | 48,81 | 48,81 |
| PCB-Komponenten (Reichelt) | 1 | | 20,82 | 20,82 |
| Einhell Kapp-Gehrungssäge | 1 | | 74,99 (sponsored) | - |
|  |  |  |  | 2.959,16 |

# Gallery and Videos


https://github.com/user-attachments/assets/d66a41c2-1b2a-4251-8147-9ce048fafd4a

https://github.com/user-attachments/assets/9bc54b41-1b58-4f63-86b1-dafbe2ec1d4e

<img src="https://github.com/user-attachments/assets/fdf07d85-dcc0-4096-af9c-986b5242d5b4" width="40%">

https://github.com/user-attachments/assets/d1f712a1-bb26-40f7-8170-52603d5620d7

<img src="https://github.com/user-attachments/assets/d9159d44-6bd0-4039-aae2-528441f34a52" width="40%">

<img src="https://github.com/user-attachments/assets/bc37a06f-46da-412d-8d78-75acd332aab3" width="40%">
