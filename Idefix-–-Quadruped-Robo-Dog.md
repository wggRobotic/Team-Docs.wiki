# History behind our robodog

Together with Antonello and Raffael, the wggRobotics team had long wanted to build a robotic dog. We finally made it happen! 

Our insperiation came from [Spot](https://bostondynamics.com/products/spot/) by Boston Dynamics and the open-source project [SpotMicro](https://spotmicroai.readthedocs.io/en/latest/). After initial tests during Consumenta 2024 in Nuremberg, we decided to redesign the dog and use different servo motors, [Waveshare ST3215 Servo-Motors](https://www.waveshare.com/wiki/ST3215_Servo), for better feedback control.

<img width="600"  alt="idefix_rendered" src="https://github.com/user-attachments/assets/a0b55f80-51b5-4a60-b191-22b90b98eda2" />

Here is the first iteration of our Idefix:

<img width="600"  alt="robodog_prototyp" src="https://github.com/user-attachments/assets/fa6cc4b4-3944-4e14-9e58-a3b119fdba75" />

# Why Quadruped?
- **Off-road capability** : Superior performance compared to wheeled or tracked vehicles on uneven terrain or steps.
- **Stability** : Stable footing and adaptive obstacle navigation.

# Mechanical Design
A robotic leg consists of several rigid segments connected to one another via joints.
The number of independently movable joints determines the degrees of freedom of the
leg. Typically, there are the following three degrees of freedom per leg:
- **Ab/Ad**: lateral movement (abduction/adduction)
- **Hip**: forward and backward movement of the leg (flexion/extension),
- **Knee**: bending and straightening of the lower leg

# Mathematical Model
 The motion is calculated using two main kinematic methods:
| Method | Mathematical Model |
| :--- | :--- |
| **Forward Kinematics** | <img src="https://latex.codecogs.com/svg.latex?\color{white}\begin{pmatrix}\theta_1\\\theta_2\\\theta_3\end{pmatrix}\to\begin{pmatrix}x\\y\\z\end{pmatrix}" height="60"> |
| **Inverse Kinematics** | <img src="https://latex.codecogs.com/svg.latex?\color{white}\begin{pmatrix}x\\y\\z\end{pmatrix}\to\begin{pmatrix}\theta_1\\\theta_2\\\theta_3\end{pmatrix}" height="60"> |

# Design
The quadruped robot was designed in Fusion 360 and subsequently manufactured using 3D
printing in combination with aluminum profiles to ensure high structural stiffness.
An iterative approach was chosen as part of the development process. The design
of the legs was refined over several iterations to gradually improve mechanical properties
such as stiffness and load-bearing capacity.
To avoid disadvantages caused by manufacturing tolerances in 3D printing and the resulting play,
all joints are designed as direct drives.

All components, a list of the parts etc. can be found here: 
[Hardware](https://github.com/wggRobotic/CAD-Files-Idefix)

<img width="400" alt="Basic_frame" src="https://github.com/user-attachments/assets/f7dab743-c86d-4090-a197-fa4000a54eba" />&nbsp;&nbsp;<img width="400" alt="Beiniterationen" src="https://github.com/user-attachments/assets/585baa58-6f69-4107-8516-9bf36ebd0349" />

# Drive Technology
Digital servo motors of the Waveshare ST3215 model are used as drives, which 
is a unique feature in the low- to mid-budget range. Typically, in this 
price range, simple RC servos are used, which have lower positioning accuracy
and offer only limited feedback capabilities.


The digital servos used, on the other hand, allow for the reading of operating parameters 
such as position, load (torque), temperature, and speed. This enables significantly 
more precise control as well as continuous condition monitoring of the drives, 
which increases both the quality of movement and the operational safety of the robot.

Despite the advantages mentioned, servo motors are only 
limitedly suitable for use in walking robots. When the feet make contact with the ground, so-called ground reaction forces occur, 
which lead to brief, high force peaks, particularly when the leg touches down. These 
loads act directly on the servos’ gearboxes, which are usually heavily reduced, and can lead to 
increased wear or mechanical damage.

<img height="350" alt="st3215-servo-1" src="https://github.com/user-attachments/assets/15dbb9c1-8dfc-493c-8739-c8d6e49d4482" />
<img height="350" alt="ST3215-Servo-details-21-3" src="https://github.com/user-attachments/assets/db995a87-1fd1-4380-b727-4b640a32e449" />

# Software
Software here:
[RoboDog](https://github.com/wggRobotic/Robodog)

