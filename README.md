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

# Control subsystem

## Data structures (buffers)

Input buffer from the remote agent:

- $^T_xc[a_{start}]$ - binary variable indicating whether the manipulator should start operating

Input buffers from the virtual effector:

- $^e_xc[^B_ET_c]$ - current position of the end-effector in the Cartesian coordinate system w.r.t. the manipulator base
- $^e_xc[g_c]$ - current status of the gripper jaw

Output to the virtual effector:

- $^e_yc[^E_ET_{d,c}]$ - target position of the end-effector in the Cartesian coordinate system w.r.t. the current position
- $^e_yc[g_{d,c}]$ - target status of the gripper jaw

Input buffers from the virtual receptor:

- $^r_xc[^K_vT_c]$ - current position of the cube relative to the camera
- $^r_xc[s_v]$ - calculated size of the cube

Internal memory of the control subsystem:

- $^cc[^B_ET_0]$ - initial position of the manipulator w.r.t. the manipulator base
- $^cc[^B_KT]$ - position of the camera w.r.t. the manipulator base
- $^cc[^B_PT]$ - position of the pallet w.r.t. the manipulator base
- $^cc[s_{req}]$ - size of the cube that can be transported
- $^cc[n]$ - number of cubes on the pallet
- $^cc[n_{row}]$ - number of cubes that can be in a row
- $^cc[n_{col}]$ - number of cubes that can be in a column


## The FSM structure

![Finite state machine \label{fsm}](./FiniteStateMachine.png){width=75%}

States:

- $^cS^0$ - Await START command,
- $^cS^1$ - Await detection of the correct cube,
- $^cS^2$ - Move effector to the position of the last correct cube on the conveyor belt,
- $^cS^3$ - Close gripper's jaws to take the cube,
- $^cS^4$ - Move effector to the release position, which is the new empty space on the pallet,
- $^cS^5$ - Open gripper's jaws o release the cube on the pallet,
- $^cS^6$ - Move effector to the initial position.

Sets of next states:

- $^cS^0 = \{^cS^1\}$
- $^cS^1 = \{^cS^2\}$
- $^cS^2 = \{^cS^3\}$
- $^cS^3 = \{^cS^4\}$
- $^cS^4 = \{^cS^5\}$
- $^cS^5 = \{^cS^6\}$
- $^cS^6 = \{^cS^0,\ ^cS^1\}$

## Transition functions and terminal conditions defining the agent's behavior

Behaviors:

- $^c\beta_0$ - Await START command,
- $^c\beta_1$ - Await detection of the correct cube,
- $^c\beta_2$ - Move effector to the position of the last correct cube on the conveyor belt,
- $^c\beta_3$ - Close gripper's jaws to take the cube,
- $^c\beta_4$ - Move effector to the release position, which is the new empty space on the pallet,
- $^c\beta_5$ - Open gripper's jaws o release the cube on the pallet,
- $^c\beta_6$ - Move effector to the initial position.

### Behavior $^c\beta_0$

Await START command.

Initial condition:

- $^cf^{\sigma}_0 \triangleq n \ge n_{row} \cdot n_{col}$ - the pallet is full, so we stop the manipulator's operation

Transition functions:

- $^e_yc^{i+1} =\ ^e_yc^i$ - Await START command, do not modify any output.
- $^cc^{i+1}[n] = 0$ - reset number of cubes on pallet.

Terminal condition:

- $^cf^{\tau}_0 \triangleq new(a_{start}) \land n = 0$ - received START command.

### Behavior $^c\beta_1$

Await detection of the correct cube.

Initial condition:

- $^cf^{\sigma}_1 \triangleq (n < n_{row} \cdot n_{col}) \land (\neg new(^K_vT_c) \lor \neg new(s_v) \lor (s_v \ge s_{req}))$ - no new cube that meets the dimension requirements has appeared yet.

Transition functions:

- $^e_yc^{i+1} =\ ^e_yc^i$ - Await detection of the correct cube, do not modify any output.

Terminal condition:

- $^cf^{\tau}_1 \triangleq new(^K_vT_c) \land new(s_v) \land (s_v \le s_{req})$ - a new cube has appeared that meets the requirements for dimension.

### Behavior $^c\beta_2$

Move effector to the position of the last correct cube on the conveyor belt.

Initial condition:

- $^cf^{\sigma}_2 \triangleq new(^K_vT_c) \land new(s_v) \land (s_v \le s_{req})$ - a new cube has appeared that meets the requirements for dimension.

Transition functions:

- $^e_yc^{i+1} =\ ^{c,e}f_2(^e_xc^i,\ ^r_xc^i,\ ^cc^i) = [^E_ET_{d,c},\ g_{d,c}]$ - making sure the gripper jaws are open and the effector moves into position to take the cube.

Terminal condition:

- $^cf^{\tau}_2 \triangleq open(g_c) \land (^B_ET_c = ^B_ET \cdot ^K_vT_c)$ - the gripper jaws are open and the effector is in position to take the cube.

### Behavior $^c\beta_3$

Close gripper's jaws to take the cube.

Initial condition:

- $^cf^{\sigma}_3 \triangleq open(g_c) \land (^B_ET_c = ^B_ET \cdot ^K_vT_c)$ - the gripper jaws are open and the effector is in position to take the cube.

Transition functions:

- $^e_yc^{i+1} =\ ^{c,e}f_3(^e_xc^i,\ ^r_xc^i,\ ^cc^i) = [^E_ET_{d,c},\ g_{d,c}]$ - keep effector in position to take the cube and close the gripper jaws.

Terminal condition:

- $^cf^{\tau}_3 \triangleq \neg open(g_c) \land (^B_ET_c = ^B_ET \cdot ^K_vT_c)$ - the gripper jaws are close at cube size and the effector is in the same position.

### Behavior $^c\beta_4$

Move effector to the release position, which is the new empty space on the pallet.

Initial condition:

- $^cf^{\sigma}_4 \triangleq \neg open(g_c) \land (^B_ET_c = ^B_ET \cdot ^K_vT_c)$ - the gripper jaws are close at cube size and the effector is in the same position.

Transition functions:

- $^e_yc^{i+1} =\ ^{c,e}f_3(^e_xc^i,\ ^r_xc^i,\ ^cc^i) = [^E_ET_{d,c},\ g_{d,c}]$ - making sure the gripper jaws are closed and the effector moves into position to release the cube on the pallet.

Terminal condition:

- $^cf^{\tau}_4 \triangleq \neg open(g_c) \land (^B_ET_c = ^B_PT \cdot ^P_xT)$ - the gripper jaws are closed to the cube size, and the effector is in the release position on the pallet.

### Behavior $^c\beta_5$

Open gripper's jaws o release the cube on the pallet.

Initial condition:

- $^cf^{\sigma}_5 \triangleq \neg open(g_c) \land (^B_ET_c = ^B_PT \cdot ^P_xT)$ - the gripper jaws are closed to the cube size, and the effector is in the release position on the pallet.

Transition functions:

- $^e_yc^{i+1} =\ ^{c,e}f_5(^e_xc^i,\ ^r_xc^i,\ ^cc^i) = [g_{d,c}]$ - open the gripper jaws
- $^cc^{i+1}[n] =\ ^cc^{i}[n] + 1$ - increment number of cubes on the pallet

Terminal condition:

- $^cf^{\tau}_5 \triangleq open(g_c)$ - the gripper jaws are open

### Behavior $^c\beta_6$

Move effector to the initial position.

Initial condition:

- $^cf^{\sigma}_6 \triangleq open(g_c)$ - gripper jaws are open

Transition functions:

- $^e_yc^{i+1} =\ ^{c,e}f_6(^e_xc^i,\ ^r_xc^i,\ ^cc^i) = [^E_ET_{d,c}]$ - move effector to the initial position

Terminal condition:

- $^cf^{\tau}_6 \triangleq (^B_ET_c = ^B_ET_0)$ - the effector is in the initial position

## Prove that the finite state machines satisfy the separability and integrality conditions

### State $^cS^0$

Sets of next state:

- $^cS^0 = \{^cS^1\}$

Separability condition:

- The only state following $^cS^0$ is state $^cS^1$, thus the separability condition is satisfied.

Integrality condition:

- We know that the terminal condition of $^cS^0$ is $new(a_{start}) \land n = 0$, which implies that $n=0$. Therefore, the initial condition of $^cS^1$ $(n < n_{row} \cdot n_{col}) \land (\neg new(^K_vT_c) \lor \neg new(s_v) \lor (s_v \ge s_{req}))$ is satisfied because $0 < n_{row} \cdot n_{col}$, and $n_{row}$ and $n_{col}$ are positive constants and $\neg new(s_v)$ is satisfied because we assume that no element is detected at the beginning, so the remaining conditions are satisfied. Thus, the integrality condition is satisfied.

$$(n < n_{row} \cdot n_{col}) \land (\neg new(^K_vT_c) \lor \neg new(s_v) \lor (s_v \ge s_{req}))$$
$$true \land (\neg new(^K_vT_c) \lor \neg new(s_v) \lor (s_v \ge s_{req}))$$
$$true \land (\neg new(^K_vT_c) \lor true \lor (s_v \ge s_{req}))$$
$$true \land true$$
$$true$$

### State $^cS^1$

Sets of next state:

- $^cS^1 = \{^cS^2\}$

Separability condition:

- The only state following $^cS^1$ is state $^cS^2$, thus the separability condition is satisfied.

Integrality condition:

- $^cf^{\tau}_1 = new(^K_vT_c) \land new(s_v) \land (s_v \le s_{req}) =\ ^cf^{\sigma}_2$ - For instance, $^cf^{\tau}_1$ is equal to $^cf^{\sigma}_2$, which means the terminal condition from $^cS^1$ corresponds to the initial condition from $^cS^2$, thus the integrality condition is satisfied

### State $^cS^2$

Sets of next state:

- $^cS^2 = \{^cS^3\}$

Separability condition:

- The only state following $^cS^2$ is state $^cS^3$, thus the separability condition is satisfied.

Integrality condition:

- $^cf^{\tau}_2 = open(g_c) \land (^B_ET_c = ^B_ET \cdot ^K_vT_c) =\ ^cf^{\sigma}_3$ - For instance, $^cf^{\tau}_2$ is equal to $^cf^{\sigma}_3$, which means the terminal condition from $^cS^2$ corresponds to the initial condition from $^cS^3$, thus the integrality condition is satisfied

### State $^cS^3$

Sets of next state:

- $^cS^3 = \{^cS^4\}$

Separability condition:

- The only state following $^cS^3$ is state $^cS^4$, thus the separability condition is satisfied.

Integrality condition:

- $^cf^{\tau}_3 \triangleq \neg open(g_c) \land (^B_ET_c = ^B_ET \cdot ^K_vT_c)= \ ^cf^{\sigma}_4$ - For instance,  $^cf^{\tau}_3$ is equal to $^cf^{\sigma}_4$, which means the terminal condition from $^cS^3$ corresponds to the initial condition from $^cS^4$, thus the integrality condition is satisfied

### State $^cS^4$

Sets of next state:

- $^cS^4 = \{^cS^5\}$

Separability condition:

- The only state following $^cS^4$ is state $^cS^5$, thus the separability condition is satisfied.

Integrality condition:

- $^cf^{\tau}_4 \triangleq \neg open(g_c) \land (^B_ET_c = ^B_PT \cdot ^P_xT) = \ ^cf^{\sigma}_5$ - For instance,  $^cf^{\tau}_4$ is equal to $^cf^{\sigma}_5$, which means the terminal condition from $^cS^4$ corresponds to the initial condition from $^cS^5$, thus the integrality condition is satisfied

### State $^cS^5$

Sets of next state:

- $^cS^5 = \{^cS^6\}$

Separability condition:

- The only state following $^cS^5$ is state $^cS^6$, thus the separability condition is satisfied.

Integrality condition:

- $^cf^{\tau}_5 \triangleq open(g_c) = \ ^cf^{\sigma}_6$ - For instance,  $^cf^{\tau}_5$ is equal to $^cf^{\sigma}_6$, which means the terminal condition from $^cS^5$ corresponds to the initial condition from $^cS^6$, thus the integrality condition is satisfied

### State $^cS^6$

Sets of next state:

- $^cS^6 = \{^cS^0,\ ^cS^1\}$

Separability condition:

- The only behavior is $^c\beta_0$ in the next state $^cS^0$ and $^c\beta_1$ in $^cS^1$, so let's check $^cf^{\sigma}_0 \land \ ^cf^{\sigma}_1$.

$$^cf^{\sigma}_0 \land \ ^cf^{\sigma}_1$$
$$= (n \ge n_{row} \cdot n_{col}) \land ((n < n_{row} \cdot n_{col}) \land (\neg new(^K_vT_c) \lor \neg new(s_v) \lor (s_v \ge s_{req})))$$
$$= (n \ge n_{row} \cdot n_{col}) \land (n < n_{row} \cdot n_{col}) \land (\neg new(^K_vT_c) \lor \neg new(s_v) \lor (s_v \ge s_{req}))$$
$$= false \land (\neg new(^K_vT_c) \lor \neg new(s_v) \lor (s_v \ge s_{req}))$$
$$= false$$

- Thus, the separability condition is satisfied.

Integrality condition:

- We know that $\neg new(s_v)$ is satisfied because we assume that no element is detected.

$$^cf^{\sigma}_0 \lor \ ^cf^{\sigma}_1$$
$$= (n \ge n_{row} \cdot n_{col}) \lor ((n < n_{row} \cdot n_{col}) \land (\neg new(^K_vT_c) \lor \neg new(s_v) \lor (s_v \ge s_{req})))$$
$$= (n \ge n_{row} \cdot n_{col}) \lor ((n < n_{row} \cdot n_{col}) \land (\neg new(^K_vT_c) \lor true \lor (s_v \ge s_{req})))$$
$$= (n \ge n_{row} \cdot n_{col}) \lor ((n < n_{row} \cdot n_{col}) \land true)$$
$$= (n \ge n_{row} \cdot n_{col}) \lor (n < n_{row} \cdot n_{col})$$
$$= true$$

- The initial condition of the next states is always satisfied, thus the integrality condition is satisfied.