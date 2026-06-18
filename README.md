# Edge Vision Autonomous Rover

## Project Overview
This repository integrates a real-time path planning application designed for embedded physical chassis configurations featuring spatial environment calculation modules.

## Core Architecture & DSA
- **Data Structure:** **2D Spatial Matrices / Grids** that represent immediate collision boundaries mapped from sensors.
- **Algorithm:** **A\*** heuristic path planning algorithm to discover short paths safely avoiding equipment hazards.
- **ML Component:** An object detection scripting engine built via Python converting bounding frames directly into discrete coordinates passed down to lower-level C registers.
