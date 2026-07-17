# Mission Overview

This document breaks the search-and-rescue challenge into its component missions
and the open engineering questions each one raises. It is our working
interpretation of the challenge, not the official brief.

## Scenario

Two RC rescue vehicles are deployed into a disaster arena. One robot is
autonomous, the other is manually controlled. Given only the arena dimensions
and potential entry/exit points, the team must distribute tasks, search for
targets, classify them, coordinate, and reach an unknown exit — all within a
20-minute cap, scored on speed.

## Mission 1 — Task Distribution

- At the start, the team has 5 minutes to decide which robot is manual and which
  is autonomous, based on the initial perception cone.
- Each robot starts on a different colored start square.
- Perception, identification, and navigation tasks are split across the two
  robots.
- Inter-robot communication must be implemented ahead of time, offline.

## Mission 2A — Perception

Detect people and classify them by body language into four categories:

| Target | Example body language | Class |
|---|---|---|
| Normal survivor | Standing, one arm raised, requesting assistance | `SAFE` |
| Injured survivor | Sitting against an obstacle, holding an injury | `INJURED` |
| Hostage | Kneeling, hands behind head, fearful posture | `HOSTAGE` |
| Threat actor | Standing near a hostage, pointing / crossed arms, dominant posture | `THREAT` |

Perception pipeline (from the Week 8 tutorial):
1. Detect objects with the stereo camera's built-in model (label, confidence,
   2D/3D bounding box, position).
2. Recover the target's 3D position using the projection model
   `[u v 1]ᵀ = K · [R | t] · [X Y Z 1]ᵀ` plus the camera depth.
3. Classify the detected person by posture.

**Open questions**
- How do we obtain the camera-to-world transform?
- Given the transform and the camera-frame depth, how do we solve for the target
  position in the world frame?
- How do we handle an inaccurate detection position?

## Mission 2B — Obstacle Avoidance

- The autonomous robot needs an algorithm to actively avoid obstacles.
- Scored on the number of obstacles bumped.

**Open question**
- What if a detected target position falls inside an obstacle region on the map,
  where the navigation stack cannot move to? How do we handle an unreachable
  goal?

## Mission 3 — Coordination

- Robots find a clue that reveals the exit location and communicate it to each
  other.
- After each robot has identified its required number of targets, both must
  reach the exit square in the shortest time possible.

## Information flow (draft)

```
detect target ──▶ recover 3D position ──▶ classify posture
      │                                        │
      ▼                                        ▼
 share intel between robots ──▶ plan path (Nav2 NavigateToPose) ──▶ navigate + avoid obstacles
      │
      ▼
 find exit clue ──▶ relay exit ──▶ both robots reach exit
```
