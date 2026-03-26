# History behind our robodog

Together with Antonello and Raffael, the wggRobotics team had long wanted to build a robotic dog. We finally made it happen! 

Our insperiation came from [Spot](https://bostondynamics.com/products/spot/) by Boston Dynamics and the open-source project [SpotMicro](https://spotmicroai.readthedocs.io/en/latest/). After initial tests during Consumenta 2024 in Nuremberg, we decided to redesign the dog and use different servo motors, [Waveshare ST3215 Servo-Motors](https://www.waveshare.com/wiki/ST3215_Servo), for better feedback control.

![idefix_rendered](https://github.com/user-attachments/assets/a0b55f80-51b5-4a60-b191-22b90b98eda2)

Here is the first iteration of our Idefix:

![robodog_prototyp](https://github.com/user-attachments/assets/fa6cc4b4-3944-4e14-9e58-a3b119fdba75)

# Why Quadruped?
- **Off-road capability** : Superior performance compared to wheeled or tracked vehicles on uneven terrain or steps.
- **Stability** : Stable footing and adaptive obstacle navigation.
# Hardware and Design

All components, a list of the parts etc. can be found here: 
[Hardware](https://github.com/wggRobotic/CAD-Files-Idefix)

# Mechanical Design
The system uses **3 degrees of freedom (DoF)**:
- **Ab/Ad:** Lateral abduction/adduction.
- **Hip:** Forward and backward movement \
      (flexion/extension).
- **Knee:** Flexion/extension of the lower leg.

# Mathematical Model
 The motion is calculated using two main kinematic methods:
| Method | Mathematical Model |
| :--- | :--- |
| **Forward Kinematics** | <img src="https://latex.codecogs.com/svg.latex?\color{white}\begin{pmatrix}\theta_1\\\theta_2\\\theta_3\end{pmatrix}\to\begin{pmatrix}x\\y\\z\end{pmatrix}" height="60"> |
| **Inverse Kinematics** | <img src="https://latex.codecogs.com/svg.latex?\color{white}\begin{pmatrix}x\\y\\z\end{pmatrix}\to\begin{pmatrix}\theta_1\\\theta_2\\\theta_3\end{pmatrix}" height="60"> |

Software here:
[RoboDog](https://github.com/wggRobotic/Robodog)
