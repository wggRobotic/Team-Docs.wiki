← Back to [Pluto – Rescue Quadruped](Pluto-–-Rescue-Quadruped) · [Chassis](https://github.com/wggRobotic/Team-Docs/wiki/Pluto%E2%80%90Chassis)

# Legs

Each of Pluto's four legs is a self-contained **leg module** with three actuators. The legs have to be light, so that they can be moved quickly, and at the same time robust enough to withstand every ground contact.

## Degrees of Freedom

Like most quadrupeds, each leg has three degrees of freedom:

| Joint | Movement | Actuator position |
| :--- | :--- | :--- |
| **Ab/Ad** | swings the whole leg sideways (abduction/adduction) | in the motor plate of the chassis, axis along the body |
| **Hip** | swings the thigh forwards and backwards | at the hip, axis across the body |
| **Knee** | bends and straightens the lower leg | at the hip, coaxial with the hip actuator |

The key idea of the design: **all three actuators sit at the hip.** None of them is mounted on the leg itself. This keeps the moving mass of the leg very small, which allows fast leg movements and reduces the impact when the foot touches the ground. The knee is driven remotely by a linkage (see [Knee Drive](#knee-drive)).

## Leg Module Overview

### Hip bracket

The **hip bracket** is a U-shaped aluminium part that connects the ab/adduction actuator with the hip and knee actuators. The two actuators lie in its curved cradle, one behind the other on a common axis. The lugs at the corners carry the connection to the ab/adduction actuator and to the bearing in the end plate of the chassis (see [Chassis – End plates](https://github.com/wggRobotic/Team-Docs/wiki/Pluto%E2%80%90Chassis#end-plates)).

To keep manufacturing simple, the bracket is made of **three flat segments**: a base plate and two side walls. Each segment can be laser cut from aluminium sheet, so no milling is needed. The segments are then bolted together with M3 screws.

<img width="600" alt="hip-joint" src="https://github.com/user-attachments/assets/7076fd8d-e7ec-428d-a493-9183a22ec511" />

### Upper leg (Thigh)

The thigh is built as a **sandwich of two 3 mm aluminium plates**, held at a fixed distance by aluminium standoffs. The large ring at the upper end is bolted to the output flange of the hip actuator. Triangular cut-outs form a truss structure that saves weight while keeping the plate stiff.

The coupling rod of the knee drive runs **between the two plates**, protected inside the thigh.

<img width="600" alt="Oberschenkel_3mm" src="https://github.com/user-attachments/assets/c680e1ee-161e-47cf-951c-d495aafda66b" />


### Lower leg (shank)

The lower leg is **SLS printed from PA12**. Pockets on the sides reduce its weight. At the upper end it has the bearing seat for the knee joint and a lever for the coupling rod; at the lower end it holds the foot.


<img width="600" alt="Unterschenkel" src="https://github.com/user-attachments/assets/83f373ae-1bc7-49d9-aa5e-a385b9c35208" />


## Knee Drive

The knee actuator sits at the hip, but it has to move the lower leg at the other end of the thigh. The motion is transmitted by a **parallelogram linkage**:

1. A **crank** is mounted on the output of the knee actuator.
2. A **coupling rod** connects the crank with a lever on the lower leg.
3. Crank and lever have the same length, and the coupling rod is as long as the thigh. Together with the thigh, they form a parallelogram.

<img width="600" alt="Parallelogramm" src="https://github.com/user-attachments/assets/094bf772-810d-4ff1-a317-35a2c275a361" />


Because opposite sides of a parallelogram always stay parallel, the lever on the lower leg is always parallel to the crank. This means: **the knee actuator directly sets the angle of the lower leg relative to the body**, independently of the position of the thigh. The actual knee angle is the difference between the knee and the hip actuator angle. This has to be taken into account in the kinematics (see [Software](Pluto-–-Software)).

<img width="40%" alt="Kupplung_Motor_Koppelstange" src="https://github.com/user-attachments/assets/07a98454-fb0f-4721-8ac3-6cfe9aff94b7" />
/> 
<img width="40%" alt="Koppelstange" src="https://github.com/user-attachments/assets/6c0825bb-147a-4e9a-bbd8-addc023adaa9" />


Crank and coupling rod are CNC machined from aluminium. Both ends of the coupling rod run in ball bearings.


## Knee Joint

The knee joint has to carry the full ground reaction forces and must not have any play. It is designed as a **fork**: the lower leg sits between the two thigh plates and rotates on two ball bearings.

<img width="1000"  alt="pluto_knee_section_en" src="https://github.com/user-attachments/assets/1bb5164a-7bfa-4a08-8e07-a9af7f7333e2" />

The whole stack (plate, washer, inner ring, spacer, inner ring, washer, plate) is clamped by two M4 screws. Only the inner rings of the bearings are clamped, so the outer rings, and with them the lower leg, can rotate freely.

<img width="600" alt="PXL_20261031_142147893 MACRO_FOCUS MP" src="https://github.com/user-attachments/assets/d6eec2b4-be50-458d-8d78-3ce1bc8aec09" />


## Test Rig

To test the leg before the chassis was finished, we built a **single-leg test rig** from aluminium profiles. The first prototype used 3D printed parts (orange) together with the aluminium thigh plates and the PA12 lower leg.

<img width="600" alt="PXL_20261031_142111221 MP" src="https://github.com/user-attachments/assets/6bb9994f-762c-4265-a5a0-955d2d838426" />

The video shows the range of motion of the leg, moved by hand:

https://github.com/user-attachments/assets/9d4e36a6-6f14-4a35-879d-56da5d66d895


