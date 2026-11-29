# Pluto – Rescue Quadruped

<img width="600" alt="Neuer_Roboterhund_Rendering" src="https://github.com/user-attachments/assets/8ecff6b9-2587-4b5d-b050-2e17195e84f0" />


Pluto is the new quadruped robot of WGG Robotics. It is the successor of our first robot dog [Idefix](https://github.com/wggRobotic/Team-Docs/wiki/5.-Idefix-%E2%80%93-Quadruped-Robo-Dog) and builds directly on everything we learned while developing it. Our goal is a fast, robust and dynamic legged robot for rescue scenarios, and a platform on which we can explore modern control methods such as Reinforcement Learning and Model Predictive Control.

The robot is currently under development, so details on this page may still change.

## From Idefix to Pluto

### What Idefix taught us

Idefix was driven by Waveshare ST3215 digital servos. They worked well and gave us valuable feedback such as position, load and temperature. However, they had two major drawbacks for a walking robot:

- **Too slow to react:** The servos could not respond fast enough for smooth and dynamic gaits.
- **Gearbox failures under load:** Every time a foot hits the ground, short but high force peaks act on the joints. The heavily reduced gearboxes inside the servos often failed under these loads.

<img width="400"  alt="569879823-db995a87-1fd1-4380-b727-4b640a32e449" src="https://github.com/user-attachments/assets/b319ad31-a852-4707-977a-4dcfa6af8d23" />


### How professional robot dogs are built

We then looked at how state-of-the-art quadrupeds solve this problem, such as the robots by Unitree and Boston Dynamics and the MIT Mini Cheetah. They use so-called **quasi-direct drive** actuators: a powerful brushless motor, similar to a drone motor, combined with a low gear ratio. This gives high torque, fast response and the ability to absorb impacts instead of breaking.

### Our choice: SteadyWin actuators

We searched for an affordable actuator based on this principle and found the **[SteadyWin GIM6010-8](https://openelab.de/products/steadywin-gim6010-8-planetengetriebemotor)**. It offers a good compromise between weight, price and torque, and it fits the budget of a student team. Pluto is designed around these actuators.

### Comparison: Idefix servo vs. Pluto actuator

| Property | Waveshare ST3215 (Idefix) | SteadyWin GIM6010-8 (Pluto) |
| :--- | :--- | :--- |
| Drive principle | Coreless DC motor + servo gearbox | Brushless motor + planetary gearbox (quasi-direct drive) |
| Gear ratio | 1:345 | 1:8 |
| Nominal voltage | 12 V | 24 V |
| Peak / stall torque | ≈ 2.9 Nm (30 kg·cm) | 11 Nm |
| Rated torque | – | 5 Nm |
| Max. output speed | 45 rpm | 420 rpm |
| Weight | 55 g | 388 g incl. driver |
| Peak torque per weight | ≈ 53 Nm/kg | ≈ 28 Nm/kg |
| Size | 45 × 35 × 25 mm | Ø 80 × 40 mm incl. driver |
| Encoder | 12 bit magnetic | 16 bit, dual encoder |
| Interface | Half-duplex UART (TTL), 1 Mbit/s | CAN |
| Backdrivable | no | yes |

### What the numbers tell us

At first glance, the servo even looks better: it delivers more torque per kilogram. The real difference lies in the gear ratio:

- **Speed:** The GIM6010-8 turns about **9 times faster**, which allows quick leg movements and fast reactions.
- **Impacts:** With a ratio of 1:345, every ground impact is transferred into a long chain of small gear wheels, and the motor cannot yield. With only 1:8, the actuator is **backdrivable**: the leg can give way and absorb the impact, just like a spring.
- **Torque control:** Because there is hardly any friction in the gearbox, the motor current is a good measure of the output torque. This makes force control possible, which is the basis for Reinforcement Learning and MPC.
- **Trade-off:** Peak torque is almost **4 times higher**, but each actuator weighs about 7 times as much. This is why weight is the main challenge for Pluto.

<!-- Sources: Waveshare ST3215 wiki, DFRobot ST3215 product page, openelab.de GIM6010-8 product page -->

<img width="400" alt="SteadyWin_GIM6010-8_Planetary_Gearmotor_Robot_Joint_Reduction_Motor-2" src="https://github.com/user-attachments/assets/d3b3045e-73bf-41cb-a489-908676a574c0" />


## Goals

With Pluto we want to achieve:

- **Faster and smoother movements** thanks to the responsive quasi-direct drive actuators
- **Robustness** for demanding rescue terrain, with joints that tolerate ground impacts
- **Advanced control methods:** Reinforcement Learning and Model Predictive Control (MPC), which were not feasible with the simple servo-based design of Idefix

## Concept Overview

### Inspired by the MIT Mini Cheetah

In appearance and dynamic behaviour, Pluto is strongly inspired by the MIT Mini Cheetah. Our motors deliver about **80–85 % of the torque** of the Mini Cheetah's actuators. We therefore scaled the robot accordingly: mass, leg lengths and overall dimensions are about 80–85 % of the original. This results in a strict mass target of **7–8 kg** for the complete robot.


<img width="400" alt="MIT-Mini-Cheetah-01_0" src="https://github.com/user-attachments/assets/b7577da1-7840-4519-a9c1-f66282c8ab55" />

### Actuation

Pluto uses **12 actuators, three per leg** (ab/adduction, hip and knee).

<img width="400"  alt="PXL_20261031_142111221 MP" src="https://github.com/user-attachments/assets/703e5fae-b2b2-4982-a8a2-0ec743e6c1af" />

### Electronics and power

The new actuators require some fundamental changes compared to our previous robots:

- **24 V power supply** instead of the 18–20 V battery packs we used before
- **CAN bus** communication instead of UART, connected to the main computer via a CAN adapter (e.g. CAN-to-USB)
- **Main computer:** still under evaluation. Candidates are a Siemens IPC and the NVIDIA Jetson Orin Nano, which we already use in [QUAC](https://github.com/wggRobotic/Team-Docs/wiki/4.-Quac-%E2%80%93-All-Terrain-Crawler)

> 📷 **IMAGE:** Block diagram of the electronics (battery, power distribution, CAN bus, computer)

The twelve actuators alone weigh about 4.7 kg. That leaves less than 3 kg for the frame, legs, battery, computer and electronics.

### Weight budget (current estimate)

| Group | Main components | Weight | Share |
| :--- | :--- | ---: | ---: |
| Actuators | 12 × SteadyWin GIM6010-8 | 4,656 g | 62 % |
| Legs | thighs (aluminium), shanks (PA12), knee shafts, linkages, bearings | 983 g | 13 % |
| Chassis | aluminium profiles 10 × 10 mm, hip motor mounts, PA12 side walls, internal plates, screws | 906 g | 12 % |
| Battery | 6S LiPo, 4.5 Ah | 615 g | 8 % |
| Computer | NVIDIA Jetson Orin Nano Dev Kit | 180 g | 2 % |
| Sensors | Luxonis OAK-D W | 91 g | 1 % |
| Cover | chassis cover (3D printed) | 76 g | 1 % |
| **Total** | | **≈ 7.5 kg** | |

Feet, cables and the CAN adapter are not yet included. The target of 7–8 kg is therefore reachable, but there is very little margin left.

Using stronger motors does not solve this problem: more torque also means more weight, so the gain is lost again. The key to Pluto is therefore a **lightweight yet stiff mechanical design**. Every component has to be optimised for weight without compromising stability.


## Detailed Documentation

- Mechanics – frame, legs, lightweight design
- Electronics – power supply, CAN bus, main computer
- Software – simulation, Reinforcement Learning, MPC

## Repositories

- CAD files: TODO
- Software: TODO