← Back to [Pluto – Rescue Quadruped](Pluto-–-Rescue-Quadruped)

# Chassis

The chassis is the backbone of Pluto. It carries the twelve actuators, the battery, the computer and the sensors, and it has to take up all the forces coming from the legs. At the same time, it must be as light as possible, since the actuators alone already use up more than 60 % of our total weight budget (see [weight budget](Pluto-–-Rescue-Quadruped#weight-budget-current-estimate)).

<img width="900" alt="chassis" src="https://github.com/user-attachments/assets/060a1c6f-eacd-4115-ac44-884c4e89d3c9" />

## Design Concept

We chose a simple and modular **frame construction**. It consists of only a few different parts:

- **Two central aluminium profiles (15 × 15 mm, 456 mm long):** One runs along the top and one along the bottom of the body. They form the backbone of the robot and take up most of the bending and torsional loads.
- **Two motor plates:** They hold the ab/adduction actuators of the front and rear legs.
- **Four aluminium profiles (10 × 10 mm, 200 mm long):** They connect the two motor plates at their corners and form a stiff box in the middle of the body. This box offers space for the battery and the electronics.
- **Two end plates:** They close the body at the front and the rear.

This "space frame" principle keeps the body stiff where the loads act and saves material everywhere else. It also makes the chassis easy to modify: single plates can be redesigned, reprinted and swapped without rebuilding the whole robot.


### Motor plates

<img width="600" alt="Motorplatte" src="https://github.com/user-attachments/assets/5ad2c235-1c99-413e-a5d5-2baa883a4043" />

Each motor plate has two large circular openings, one for the ab/adduction actuator of the left leg and one for the right leg. The actuators are bolted to the plate around these openings.

Above and below, U-shaped **profile clamps** with gussets are integrated directly into the plate. The plate is slid onto the central 15 × 15 mm profiles and screwed tight. This way, no additional brackets are needed and the forces of the legs are transferred directly into the backbone.

### End plates

<img width="600" alt="Frontplatte" src="https://github.com/user-attachments/assets/7e624053-812b-4817-b869-16ca6a55d7bc" />

The end plates use the same integrated profile clamps. In addition, each end plate holds a ball bearing for each of the two leg modules. This way, every leg module is supported at two points: on one side by the ab/adduction actuator in the motor plate, on the other side by the bearing in the end plate. The actuator therefore only has to provide the rotation, while the bending loads from the leg are shared between both supports.

Further openings in the plate leave room for cables and connectors, and the front plate also carries the camera mount.

<!-- TODO: purpose of the openings (cables, USB, switch?), material and wall thickness -->


## Hip Modules

Between the motor plates and the end plates sit the **hip modules**. Each hip carries the three actuators of one leg:

- the **ab/adduction actuator**, mounted in the motor plate with its axis along the body, swings the whole leg sideways,
- the **hip and knee actuators**, mounted coaxially at the side, move the thigh and the lower leg.

The actuators are held by **aluminium motor mounts**, because this is where the highest forces are introduced into the frame.

Placing the knee actuator at the hip instead of at the knee keeps the mass close to the body. The legs stay light, which makes fast leg movements possible. The knee is driven by a **coupling rod** running inside the thigh.

Their design, the arrangement of the actuators and the knee drive are described on the page Pluto – Legs.

## Front Sensor Mount

At the front of the chassis sits a **Luxonis OAK-D W** stereo depth camera. It is mounted on the front end plate, giving it a wide, unobstructed field of view.

<!-- TODO: further sensors (lidar, thermal camera …)? -->



<!-- TODO: values from CAD estimate, update after weighing the real parts -->

## Manufacturing

- **Aluminium profiles:** 15 × 15 mm cut to 456 mm, 10 × 10 mm cut to 200 mm
- **Motor plates and end plates:** SLS printed from PA12. SLS printing produces strong, isotropic parts without support structures, so complex shapes such as the integrated profile clamps and gussets can be printed in one piece.
- **Cover:** 3D printed in-house

## Design Decisions and Lessons Learned

<!-- TODO: e.g. why profiles + plates and not a monocoque or a CFRP plate design; experiences from Idefix (aluminium profiles + 3D printing were already used there) -->

## Open Points

- [ ] Stiffness test of the frame under load
- [ ] Position of battery and Jetson inside the body (centre of mass!)
- [ ] Cable routing through the plates