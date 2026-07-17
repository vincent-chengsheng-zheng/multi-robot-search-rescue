# Multi-Robot Search & Rescue

Autonomous multi-robot coordination for a simulated urban search-and-rescue
challenge, built for SUTD 51.515 *Fundamentals of Robotics and Multi-Robot
Systems* (group challenge component).

## Overview

A major disaster has struck an urban area. Infrastructure is partially damaged,
visibility is limited, and responders cannot immediately enter. Two RC rescue
vehicles — one autonomous, one manually controlled — must coordinate to search a
20 × 20 m arena, detect and classify targets, share intelligence with each
other, and reach an unknown exit point in the shortest time possible
(20-minute cap).

## Missions

| Mission | Goal |
|---|---|
| **1 — Task Distribution** | Decide manual vs. autonomous roles from the initial perception cone; set up inter-robot communication offline. |
| **2A — Perception** | Detect people and classify them by body language: `SAFE` / `INJURED` / `HOSTAGE` / `THREAT`. |
| **2B — Obstacle Avoidance** | The autonomous robot actively avoids obstacles (graded on the number of collisions). |
| **3 — Coordination** | Find the clue to the exit location, relay it between robots, and bring both robots to the exit square. |

## Arena

- 20 × 20 m, boundaries marked with tape / cardboard.
- Four 3 × 3 m start zones (red / blue / green / yellow).
- 10 × 10 m central search area with a 2–3 m buffer corridor.

## Tech stack

- **ROS 2** — nodes, topics, services, and actions for the perception–control loop.
- **1/10-scale self-driving RC car** — course hardware platform.
- **ZED2 stereo camera** — object detection and depth (see the projection model in `docs/`).
- **Nav2** — autonomous navigation via the `NavigateToPose` action.

## Repository structure

```
.
├── docs/        # Mission breakdown and design notes
└── src/         # ROS 2 packages (perception, navigation, coordination)
```

## Getting started

_To be added once the workspace layout and hardware setup are fixed._

## Team

- Vincent Zheng ([@vincent-chengsheng-zheng](https://github.com/vincent-chengsheng-zheng))
- _TBD_
- _TBD_
