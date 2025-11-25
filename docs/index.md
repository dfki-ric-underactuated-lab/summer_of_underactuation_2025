---
title: "Summer of Underactuation 2025"
author: Shubham Vyas, Dennis Mronga
github: https://github.com/dfki-ric-underactuated-lab/
---

![Summer of Underactuation 2025 Group Photo (left to right: )](static/figures/summer_of_underactuation_2025.png)

# Event Summary

The  [Underactuated Lab](https://robotik.dfki-bremen.de/en/research/research-facilities-labs/underactuated-lab/) at [DFKI Robotics Innovation Center](https://robotik.dfki-bremen.de/en/startpage.html) is committed to pushing the limits of our robots to achieve animal-like physical/athletic intelligence. Our lab generally hosts a bunch of exchange students with diverse backgrounds from all over Europe with a shared vision of developing athletic intelligence for underactuated robotic systems. The Summer of Underactuation 2024 event intends to highlight the scientific work of the exchange students working with the underactuated lab to everyone working at DFKI-RIC. We would like to invite you to join us on 31st July 2024 (Wednesday) from 14:00 to 17:00 in the B0.10 seminar room to enjoy (among others) quadruped locomotion in uneven terrain, real-time obstacle detection for a parkour hopping robot, monkey-like brachiation movements, humanoid state estimation, and optimal pendulum swing-up. Free pizzas will be provided for all the attendees afterwards.

| Time Slot      | Presentation                                   | Speakers                                                |
|----------------|------------------------------------------------|---------------------------------------------------------|
| 13:00 – 13:05  | Welcome Note                                   | Prof. Frank Kirchner |
| 13:05 – 13:15  | Underactuated Lab Introduction                 | Shubham Vyas |
| 13:15 – 14:00  | Presentations                                  | Blanka Burchard, Ahmad Baker, Lukas Skuras |
| 14:00 – 14:15  | Coffee break                                   |         |
| 14:15 – 15:15  | Presentations                                  | Adrian Danzglock, Jakob Middelberg, Maximilian Jahn |
| 15:15 – 15:45  | Demo session               |   |
| 15:45 – 15:45  | Late Lunch + Poster Session                 |     |

# Event Proceedings

In the following, you can find the proceedings from the event with the talks and abstracts.

## Foreword by Prof. Frank Kirchner

Prof. Frank Kirchner gives a forword and explains the idea of the Underactuated Lab. 

## Underactuated Lab Introduction by Shubham Vyas

[![](static/figures/foreword.png)](static/presentations/foreword.pdf)

##  Contact-Implicit Control for a Vertical Hopper by Blanka Burchard

**Abstract** Legged robots offer promising mobility in complex environments but pose significant 
control challenges due to their nonlinear, hybrid dynamics. Model Predictive Control (MPC) is 
widely used but struggles with high computational costs due to nonlinear contact models, often 
relying on predefined contact sequences that limit optimality. Contact-implicit methods address 
this by encoding contact modes through the Signorini condition, integrating contact constraints 
directly into the system dynamics and reducing numerical complexity. However, strict linear 
complementarity can hinder contact transitions, trapping the system in initial contact states. 
Relaxation methods enable dynamic discovery of contacts but may compromise realism. This 
thesis explores a contact-implicit controller for a vertical hopper that autonomously discovers 
contact modes without predefined sequences or footholds. It uses a multiple shooting iLQR 
approach, combining hard contact modeling in the rollout with a relaxed backward pass, 
balancing realism and adaptability.

[![](static/figures/blanka.png)](static/presentations/blanka.pdf)

## Pull-up with Humanoid Upper Body by Ahmad Baker

**Abstract** In recent years, humanoid robots have made great progress in dynamic control and in 
using high-torque electric motors with low gear reduction. These advances allow them to perform 
complex movements that require high power density, coordination, and precision, preparing 
them for tasks in industry, rehabilitation, and everyday assistance. This master’s thesis focuses on 
developing a humanoid upper body capable of performing pull-ups with at least 40 kg of load. The 
goal is to improve the power density and dynamic capabilities of robots, expanding their possible 
applications. The research includes the mechanical design with structural optimization, drive 
system design, and basic control of the system. The results help prepare robots for demanding 
tasks in rehabilitation, sports, and daily life.

## Hydrobatic maneuvers and control of a small weight AUV by Lukas Skuras

**Abstract** The field of Hydrobatics presents formidable engineering challenges for underwater 
robotics. Previous work has shown autonomous underwater vehicles (AUVs), capable of 
performing various maneuvers with optimal control solutions. However, these AUVs are still 
unfit for tight spaces and fast maneuvers. A metric of maneuverability is the thrust-to-weight 
ratio (thrust by gravitational force), of which most AUVs show less than 1. This Thesis will show, 
that improved hydrobatic maneuvers and even jumps out of water (multi-domain trajectories) 
are possible. For this, the high thrust-to-weight (> 4) AUV "Arrow" will be used as hardware, 
together with optimal control methods. These consist of trajectory generation via direct 
transcription and time-varying linear quadratic regulators (TVLQR) for stabilization. The System 
will be validated, first in simulation and afterwards with real-world tests. Trajectories include a 
change of orientation (inverted pendulum), circular motion ("loopings"), and jumps out of water 
with planned ballistic flights.

[![](static/figures/lukas.png)](static/presentations/lukas.pdf)

## Footstep Planning from Vision Using Reinforcement Learning by Adrian Danzglock

**Abstract** This thesis explores the development of a reinforcement learning (RL) policy for 
generating traversable footstep sequences directly from point cloud data. The proposed method 
aims to enable a robot to navigate environments with discontinuous but traversable surfaces, 
such as a Chinese garden with stepping stones surrounded by non-traversable terrain. For 
benchmarking, a baseline approach will be implemented, combining elevation mapping, 
clustering, RANSAC-based plane estimation, and mixed-integer linear programming (MILP) to 
solve the 3D footstep placement problem. The RL policy will be trained to identify feasible 
footholds and plan a safe walking path, leveraging visual perception to handle complex terrain 
geometry. The ultimate goal is a vision-based footstep planner capable of robust, real-time 
decision-making in irregular natural environments

[![](static/figures/adrian.png)](static/presentations/adrian.pdf)

## Footstep Planning from Vision Using Reinforcement Learning by Jakob Middelberg

**Abstract** Quadratic Programs (QPs) are widely used in optimization-based control for walking 
robots, especially Model Predictive Control (MPC) and Whole-Body Control (WBC). The controller 
design requires the selection of a suitable QP formulation and QP-Solver to compute the desired 
control output efficiently. While general performance benchmarks exist for QP-Solvers, there 
aren’t many studies that compare optimal formulations, computational hardware and solver 
performance. This work focuses on comparing dense and sparse QP formulations alongside 
multiple solving methods on different hardware architectures, examining the computational 
efficiency in dynamic walking of four-legged robots using MPC. In order to enable a cross-hardware comparison, 
a Solve Frequency per Watt (SFPW) metric is introduced as a performance 
measure. The benchmarks also extends to WBC, which is used for trajectory stabilization on the 
quadruped at DFKI. As a result, this works findings serve as a practical guideline on which 
formulations, solvers and computational hardware to choose in order to achieve maximum 
efficiency, thereby enabling an extended range and more versatile movements for quadrupedal 
robots

[![](static/figures/jakob.png)](static/presentations/jakob.pdf)

##  Footstep Planning for Bipedal Robot HyPer-1 by Maximilian Jahn

**Abstract** This thesis presents a comparative study of two different footstep planning 
approaches for DFKI´s bipedal research platform HyPer-1: a heuristic method based on the 
principles outlined by Marc Raibert and a model-based method using the 3D Linear Inverted 
Pendulum Model (3D LIPM). The goal is to achieve robust and adaptive bipedal locomotion by 
generating feasible step and gait sequences based on user input in the form of velocity 
commands. Both planners are first developed and tested in simulation and then integrated into 
the control framework of the HyPer-1 bipedal robot. The thesis evaluates the trade-offs 
between the reactive simplicity of heuristic planning and the precision of model-based 
strategies, offering insight into real world applications of bipedal legged locomotion.

[![](static/figures/max.png)](static/presentations/max.pdf)

## State Estimation of the Bipedal Robot HyPer-1 by Christoph Mueller

**Abstract** This thesis presents the design and implementation of a real-time state estimation 
algorithm for the bipedal research platform HyPer-1 based on an Extended Kalman Filter (EKF). 
The EKF estimates the robot’s complete state that consists of base pose, linear velocity, 
orientation, and foot positions exclusively from proprioceptive sensor data. IMU measurements 
are used as inputs for the EKF prediction step, while joint encoder data is used in the update step 
for leg odometry based corrections. Additionally, a contact detection algorithm based on 
estimated joint torques determines which feet are in contact with the ground and are 
subsequently considered in the leg odometry. This integration enables robust estimation without 
reliance on exteroceptive sensor data. The proposed approach is validated through quantitative 
comparison against both ground-truth motion capture data and the robot’s onboard filtering 
systems.

[![](static/figures/christoph.png)](static/presentations/christoph.pdf)
