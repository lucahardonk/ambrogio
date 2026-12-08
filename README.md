[README.md](https://github.com/user-attachments/files/36062472/README.md)
# Ambrogio

**Tracked differential-drive robot — first robotics project**

![Ambrogio project poster](https://cdn.abacus.ai/images/9cee9452-e8a7-4cad-bc0f-20fa5aa7d08a.png)

A tracked differential-drive robot toy, later modified into an autonomous indoor rover. An ultrasonic sensor on the front measures the distance ahead to detect walls and estimate the free path, while infrared proximity sensors handle wall detection plus carpet and stair edges. Simple, but effective at traversing indoor spaces.

---

## Overview

Ambrogio started life as a tracked toy chassis and became the first real robotics project: a small rover that drives itself around a room without falling down the stairs. The design goal was deliberately modest — no mapping, no SLAM, no camera — just reliable reactive navigation built from cheap, well-understood parts.

| | |
|---|---|
| **Name** | Ambrogio |
| **Type** | Tracked differential-drive rover |
| **Purpose** | Reactive indoor navigation |
| **Status** | v1.0 — working |
| **Build** | Modified toy chassis + Arduino-compatible electronics |

---

## Drivetrain

Two independent tracks, one per side, each driven by its own motor. Steering is differential: equal track speeds drive straight, a speed difference curves the robot, and opposite track speeds turn it on the spot. Because the tracks are continuous and heavily textured, the robot keeps grip on tile, wood and low-pile carpet, and the sprung tensioners at the front keep the tread wrapped tight around the wheels.

Turning in place is the key property here — it means the robot never needs a steering servo, and it can back out of a corner it has already committed to.

---

## Sensing

### Ultrasonic — HC-SR04

Mounted in the centre of the front face, the HC-SR04 fires a burst of ultrasound and times the echo to measure the distance to whatever is ahead. That single number is what the robot uses to decide whether the path in front of it is free, and how much room it has left before it has to turn.

### Infrared proximity

Small IR sensor boards sit in the side cutouts of the shell and along the bottom front of the chassis. Each pair of an IR emitter and photodiode detects a nearby surface by reflection, which covers three jobs the ultrasonic sensor cannot do on its own:

- **Walls** to the side, for keeping clearance in narrow gaps
- **Carpet edges**, where the floor surface changes under the robot
- **Stairs**, where the floor simply stops

The IR boards have potentiometers for adjusting detection threshold, which matters because carpet and dark flooring reflect far less than bare tile.

---

## Electronics

| Component | Role |
|---|---|
| **Elegoo UNO R3** | Microcontroller — reads the sensors, drives the motors |
| **L298N dual H-bridge** | Motor driver — sets direction and speed of each track independently |
| **HC-SR04** | Front ultrasonic distance sensor |
| **IR proximity boards** | Side wall detection, carpet and stair edge detection |
| **Tracked chassis** | Two motors, two tracks, sprung tensioners |

The L298N takes the low-current logic signals from the UNO and switches the higher current the motors need, with one H-bridge channel per track. That is what makes independent track control — and therefore differential steering — possible.

---

## How it behaves

1. Drive forward while the ultrasonic sensor reports clear space ahead.
2. When an obstacle comes within range, stop and turn in place to find a free heading.
3. Use the side IR sensors to keep clearance from walls while passing through gaps.
4. Use the floor-facing IR sensors to stop at carpet edges and stair drops rather than driving over them.
5. Repeat — the behaviour is purely reactive, with no map and no memory of where it has been.

---

## Repository contents

```
README.md          this file
poster/            project poster (A2 portrait)
```

---

## Notes and next steps

This is a v1.0 reactive rover. The obvious directions from here are encoder feedback on the tracks for odometry, a proper distance-and-turn decision layer instead of fixed thresholds, and eventually some form of mapping so the robot can remember a room rather than rediscovering it every run.

---

*First robotics project — simple, robust indoor navigation.*
