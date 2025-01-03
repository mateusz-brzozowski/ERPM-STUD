---
title: "Robot Programming Methods"
author: Mateusz Brzozowski, 310608
geometry: margin=2cm
header-includes:
    - \usepackage{float}
    - \floatplacement{figure}{H}
    - \renewcommand{\figurename}{Figure}
    - \usepackage{hyperref}
---

# Problem

Design a controller for a system defined as follows:

- The system includes a manipulator with six degrees of freedom, equipped with a binary-state gripper and an RGB-D camera (Kinect), as well as a conveyor belt with a black belt. The manipulator has six electric motors with encoders attached to their rotors. The conveyor belt moves at a constant speed of 0.1 m/s – the conveyor belt is not controlled by the designed system. The maximum opening of the gripper's jaws is 5 cm. The position of the conveyor belt and the camera relative to the robot's base is known (specified by the system designer).
- Yellow cubes with the following side lengths move along the conveyor belt: 4 cm, 6 cm, and 8 cm. The robot's task is to pick up only the smallest cubes moving on the conveyor belt and place them on a pallet measuring 100 cm x 100 cm. The cubes must be arranged on the pallet in a 20 x 20 configuration. The cubes fall onto the beginning of the conveyor belt separately every 40 seconds. Their initial position and orientation are random. The conveyor belt is 0.3 m wide and 1.2 m long.
- The system starts operating upon receiving the START command and stops when the pallet is full. START commands are issued by a remote agent, which does not need to be defined. Pallet replacement is the task of other devices not controlled by the designed system. After replacing the pallet, the system is restarted with the START command.

You need to define the system's structure in terms of agents, including:

- The internal structure of the agents,
- The sampling frequencies of the agents' subsystems (i.e., the iteration period of each subsystem's behavior),
- General behavior of virtual effectors and receptors (a general statement about what these subsystems do is sufficient – it is not necessary to define transition functions or finite state machines managing these subsystems),
- Prove that the finite state machines satisfy the separability and integrality conditions,
- Transition functions and terminal conditions defining the agent's behavior (only for the control subsystem) – these should be specified in mathematical terms; error conditions are assumed not to be necessary,
- The FSM structure of the control subsystem referring to the behaviors defined above,
- Data structures (buffers) of the agent's control subsystem.

The controller design should be specified using the formalism presented in the lecture notes.


# Assumptions

**Manipulator**

- Degrees of freedom: 6
- Operating frequency: 500 Hz
- **Gripper**:
    - States: Binary-state
    - Operating frequency: 500 Hz
    - Maximum jaw opening: 5 cm

**Camera**

- Position: Above the conveyor belt, predefined position relative to the robot base
- Operating frequency: 30 Hz

**Conveyor Belt**

- Control: Independent of the system
- Position: Predefined position relative to the robot base
- Dimensions: 0.3 m wide, 1.2 m long
- Speed: 0.1 m/s
- Color: Black
- Cube Handling Time: 12 seconds to pick up a cube before it reaches the end ($\frac{1.2 m}{0.1 m/s} = 12 s$)

**Pallet**

- Dimensions: 1 m x 1 m
- Grid: 20 x 20 arrangement for cubes
- Replacement: Handled externally
- Position: Predefined position relative to the robot base

**Cubes**

- Color: Yellow
- Sizes: 4 cm, 6 cm, 8 cm (only 4 cm cubes are picked up)
- Frequency: One cube every 40 seconds
- Position and Orientation: Random initial position and orientation

**Remote Agent**

- Commands: START to begin operation, stops when the pallet is full

**Operational Flow**

1. The system awaits a START signal from the remote agent.
1. The camera detects cubes on the conveyor belt.
1. The system identifies 4 cm cubes.
1. The manipulator picks up the identified 4 cm cube within 12 seconds.
1. The manipulator places the cube on the pallet in a 20 x 20 grid.
1. Steps 2-5 are repeated until the pallet is full.
1. The system stops when the pallet is full.

# Coordinate frames

![Coordinate frames \label{cor_frames}](./Coordinates.png)

Notation in Figure \ref{cor_frames}:

- $B$ - robot base reference frame (global frame),
- $E$ - end-effector frame,
- $K$ - Kinect frame,
- $P$ - pallet frame,
- $v$ - v-th object frame,
- $c$ - current pose,
- $T$ - transformation,
- $^B_KT$ - Kinect wrt base,
- $^B_ET$ - effector wrt base,
- $^B_PT$ - pallet wrt base,
- $^K_vT$ - v-th object wrt Kinect,
- $^B_vT$ - v-th object wrt base,
- $^E_vT$ - v-th object wrt effector.

