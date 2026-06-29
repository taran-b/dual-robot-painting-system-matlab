# dual-robot-painting-system-matlab
Dual-Robot Autonomous Painting System — MATLAB Robotics System Toolbox, Constraint-Based IK

# Overview
Designed and implemented a dual 6-DOF serial manipulator system capable of autonomously rendering arbitrary text on a vertical surface. Developed a constraint-based generalised inverse kinematics framework enforcing simultaneous position (±1mm), orientation (±5°), and joint limit constraints. Implemented spatial work decomposition to partition tasks between robots in parallel, achieving a 40% reduction in task completion time. Validated through three-way collision detection (robot-to-environment and robot-to-robot) with zero collisions across all test cases. IK success rate exceeded 94% across the full A–Z alphabet.

# Simulation Env
<img width="652" height="495" alt="image" src="https://github.com/user-attachments/assets/d26022ba-bc4c-49fc-a4d9-4248defb31e6" />

# Workzone Decomposition
<img width="701" height="406" alt="image" src="https://github.com/user-attachments/assets/2acb8d1a-819b-404a-831c-ff16fae91948" />

# Simple Geometry Testing
<img width="543" height="293" alt="image" src="https://github.com/user-attachments/assets/98203b54-8d40-4dfa-80f8-80a38c92f066" />

# Complex Multi Stroke Testing
<img width="556" height="278" alt="image" src="https://github.com/user-attachments/assets/0714a7b0-f4cc-4585-9817-88cfd34cf8eb" />

# Curved Path Testing
<img width="576" height="292" alt="image" src="https://github.com/user-attachments/assets/3a12353a-d1a1-4575-9455-6f28525784f5" />

# Full String Testing
<img width="601" height="289" alt="image" src="https://github.com/user-attachments/assets/05554cfc-6209-4e36-8485-47147c15e84e" />
