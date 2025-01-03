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

### Manipulator

- Degrees of freedom: 6
- Operating frequency: 500 Hz
- Gripper:
    - States: Binary-state
    - Operating frequency: 500 Hz
    - Maximum jaw opening: 5 cm

### Camera

- Position: Above the conveyor belt, predefined position relative to the robot base
- Operating frequency: 30 Hz

### Conveyor Belt

- Control: Independent of the system
- Position: Predefined position relative to the robot base
- Dimensions: 0.3 m wide, 1.2 m long
- Speed: 0.1 m/s
- Color: Black
- Cube Handling Time: 12 seconds ($\frac{1.2 m}{0.1 m/s} = 12 s$) to pick up a cube before it reaches the end

### Pallet

- Dimensions: 1 m x 1 m
- Grid: 20 x 20 arrangement for cubes
- Replacement: Handled externally
- Position: Predefined position relative to the robot base

### Cubes

- Color: Yellow
- Sizes: 4 cm, 6 cm, 8 cm (only 4 cm cubes are picked up)
- Frequency: One cube every 40 seconds
- Position and Orientation: Random initial position and orientation

### Remote Agent

- Commands: START to begin operation, stops when the pallet is full

### Operational Flow

1. The system awaits a START signal from the remote agent.
2. Waiting for the camera to detect the correct cube on the conveyor belt.
    - The system identifies yellow cubes on the conveyor belt, measures their size, and determines their position and orientation, discarding any cube larger than 4 cm.
3. The manipulator moves to the take position
4. The gripper's jaws close and take the cube.
5. The manipulator moves to the position where the cube will be placed on the pallet in a 20 x 20 grid.
    - The pallet is divided into 20x20 squares, each measuring 5x5 cm. The first cube is placed in the upper left corner, 0.5 cm from the left and top edges. Each subsequent cube in the row is spaced 1 cm from the previous cube and 0.5 cm from the top edge. The next rows are spaced 1 cm from the cubes in the previous row.
6. The gripper's jaws open and release the cube
7. The manipulator returns to the starting position
8. Steps 2-7 are repeated 400 times ($20 * 20 = 400 cubes$) until the pallet is full.
9. Return to step one in idle state.

# Coordinate frames

![Coordinate frames \label{cor_frames}](./Coordinates.png){width=75%}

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

# The internal structure of the agents

![Internal structure of the agent \label{int_struct}](./InternalStructure.png){width=60%}

Notation in Figure \ref{int_struct}:

- $a$ - agent
- $c$ - control subsystem,
- $E$ - real effector representing manipulator with gripper,
- $R$ - real receptor representing the RGB-D Camera,
- $e$ - virtual effector,
- $r$ - virtual receptor,
- $x$ - input,
- $y$ - output.

# The sampling frequencies of the agents' subsystems

### Real effector

The real effector operates at a frequency of 500 Hz, in line with the frequency of the manipulator and gripper motors. Updates are sent every 2 ms to maintain synchronization.

### Real receptor

The Kinect camera operates at a sampling frequency of 30 Hz. Therefore, the real receptor generates and transmits new RGB and depth reading matrices every $\frac{100}{3}$ ms to the virtual receptor.

### Virtual effector
The virtual effector operates at a frequency of 500 Hz, which corresponds to the frequency of the real effector.

### Virtual receptor

The virtual receptor operates at a frequency of 30 Hz, which corresponds to the frequency of the real receptor.

### Control subsystem

The control system operates at a frequency of 500 Hz, just like the effector, ensuring maximum synchronization and responsiveness. In contrast, the virtual receptor generates data at a lower frequency of 30 Hz. Despite this difference, the constant speed of the conveyor belt allows for accurate estimation of the blocks' positions at any desired frequency.

# General behavior of virtual effectors and receptors

### Virtual effector

The virtual effector receives the target end position of the end-effector from the control system and, based on it, determines an intermediate position for the given interval, taking into account the previous, current, and target positions. It processes information about the motor rotations and the state of the gripper provided by the real effector to determine the end position of the effector, while simultaneously updating its internal memory for future calculations. Then, the virtual effector returns the calculated position of the real effector and the current state of the gripper to the control system.

### Virtual receptor

The virtual receptor processes data from the real receptor, which is an RGB-D camera.

Based on the data received from the RGB-D camera, such as color and depth, it recognizes yellow cubes and calculates for each cube: size, position, and orientation. It returns the position relative to the camera and the size of the detected cubes.

# Prove that the finite state machines satisfy the separability and integrality conditions

## Finite state machine

![Finite state machine \label{fsm}](./FiniteStateMachine.png){width=75%}

States:

- $^cS^0$ - Await START command,
- $^cS^1$ - Await detection of the correct cube,
- $^cS^2$ - Move effector to the position of the last correct cube on the conveyor belt,
- $^cS^3$ - Close gripper's jaws to take the cube,
- $^cS^4$ - Move effector to the release position, which is the new empty space on the pallet,
- $^cS^5$ - Open gripper's jaws o release the cube on the pallet,
- $^cS^6$ - Move effector to the initial position.

Behaviors:

- $^c\beta_0$ - Await START command,
- $^c\beta_1$ - Await detection of the correct cube,
- $^c\beta_2$ - Move effector to the position of the last correct cube on the conveyor belt,
- $^c\beta_3$ - Close gripper's jaws to take the cube
- $^c\beta_4$ - Move effector to the release position, which is the new empty space on the pallet,
- $^c\beta_5$ - Open gripper's jaws o release the cube on the pallet,
- $^c\beta_6$ - Move effector to the initial position.

Sets of next states:

- $^cS^0 = \{^cS^1\}$
- $^cS^1 = \{^cS^2\}$
- $^cS^2 = \{^cS^3\}$
- $^cS^3 = \{^cS^4\}$
- $^cS^4 = \{^cS^5\}$
- $^cS^5 = \{^cS^6\}$
- $^cS^6 = \{^cS^0,\ ^cS^1\}$

# Buffers

### Virtual effector buffers

Input buffers from the control subystem:

- $^c_xe[^E_ET_{d,c}]$ - desired relative pose of the end-effector $E$ w.r.t. current $E$ pose - for Point to Point motion,
- $^c_xe[a_{d,c}]$ - desired gripper state.

Output to the control subsystem:

- $^c_ye[^B_ET_{c}]$ - current pose of the end-effector $E$ w.r.t. the robot base $B$,
- $^c_ye[a_{c}]$ - current gripper state.

Input buffers from the real effector:

- $^E_xe[m_c]$ - current motor rotations,
- $^E_xe[g_c]$ - current gripper state.

Output to the real effector:

- $^E_ye[m_{d,c}]$ - desired motor rotation increments,
- $^E_ye[g_{d,c}]$ - desired gripper state.

Internal memory of the virtual effector:

- $^ee[\theta_p]$ - previous joint configuration, used to determine the appropriate solution for the inverse kinematics problem,
- $^ee[l]$ - the distances between consecutive motor bases, critical for effector pose calculation,
- $^ee[v_m]$ - the maximum speed of each motor, used to constrain motion during operations.

### Virtual receptor buffer


### Control subsystem buffer