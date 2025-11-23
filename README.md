# Modified Global Path Planning Algorithm for Cobot Navigation

![ROS 2](https://img.shields.io/badge/ROS2-Humble-22314E?style=for-the-badge&logo=ros&logoColor=white)
![Nav2](https://img.shields.io/badge/Nav2-Navigation-blue?style=for-the-badge&logo=ros&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Simulation](https://img.shields.io/badge/Simulation-Gazebo-orange?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Paper_Accepted-success?style=for-the-badge)

## 📖 Project Summary
This research project addresses a critical safety issue in Human-Robot Interaction (HRI): the unpredictability of default robotic path planning. I developed a novel **Post-Processing Global Planner Plugin** for the ROS 2 Navigation Stack (Nav2). 

By acting as a filter over the standard Navfn planner, this algorithm transforms standard curved, oscillating paths into **safer, predictable rectilinear (straight-line) paths**. Validated across three custom simulation environments, the system demonstrates a significant reduction in heading-angle oscillations, resulting in smoother motion that is easier for humans to predict in shared spaces. **This work has been accepted for publication.**

---

## 🚩 The Problem
While developing assistive robots for elderly care, I observed that the default ROS 2 `Navfn` planner produces paths with continuous curvature and frequent micro-corrections. In shared environments:
1.  **Unpredictability:** Humans struggle to anticipate the robot's next move due to constant arcing.
2.  **Safety Risks:** Ambiguous movement increases the cognitive load on humans and potential collision risks.
3.  **Inefficiency:** Oscillating heading angles contribute to wear on mechanical components.

## 💡 The Solution
A custom waypoint-pruning algorithm that mimics human movement strategies: moving in straight lines with distinct, clear turns.

### Technical Approach: Waypoint-Pruning Strategy
Instead of rewriting the A* core, this solution is a robust post-processing layer:
1.  **Input:** Receives the dense waypoint list from the default planner.
2.  **Linearization:** Iterates through points and calculates the deviation between consecutive segments. If deviation is within tolerance, it merges segments into a straight line.
3.  **Obstacle-Aware Correction:** The algorithm projects the new straight path onto the **Nav2 Global Costmap**.
4.  **Collision Avoidance:** If the optimized straight line intersects an obstacle, a radial search locates the nearest safe intermediate node to ensure a collision-free path.

---

## 📂 Repository Structure

The repository is structured into distinct modules for simulation, navigation configuration, and testing API.

```bash
Modified-Global-Path-Planning-Algorithm/
├── building_editor_models/  # Custom Gazebo models (Maze, Walls)
├── maps_final/              # Generated Occupancy grids (.pgm) and metadata (.yaml)
├── nav2_command_api/        # Python API for sending navigation goals programmatically
├── nav2_ws/                 # Workspace containing Nav2 parameter configuration
└── turtlebor3_ws_final/     # Main workspace for Simulation and Robot Description
    └── turtlebor3_ws/src/
        ├── turtlebot3_gazebo/    # Custom worlds (House, Maze, World)
        └── turtlebot3_simulations/
