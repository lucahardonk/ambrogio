# Ambrogio

My first robotics project: a tracked differential-drive toy robot that I stripped down and rebuilt with my own electronics, so it could drive around indoors by itself, avoiding obstacles, walls, carpets and stairs.

![Type: Personal project](https://img.shields.io/badge/Type-Personal%20project-blue)
![Status: Retired](https://img.shields.io/badge/Status-Retired-lightgrey)
![Category: Robotics](https://img.shields.io/badge/Category-Robotics-red)
![Arduino](https://img.shields.io/badge/Arduino-00878F?logo=arduino&logoColor=white)

![Ambrogio project poster: tracked robot with front ultrasonic sensor and side infrared boards](project_poster.png)

## 📚 Contents

- [Project Description](#project-description)
- [How it works](#operation)
- [Technology and engineering decisions](#technology)
- [Project structure](#structure)
- [File guide](#files)
- [Installation and setup](#setup)
- [Project photos](#photos)
- [Hardware and components](#hardware)
- [Authors and contributions](#authors)
- [Future work](#future)

<a id="project-description"></a>
## 🎯 Project Description

Ambrogio started life as a tracked toy chassis. I removed **all** the original electronics and replaced them with my own microcontroller, motor driver and sensors. It became a small rover that explores a room without hitting walls or falling down the stairs.

The goal was deliberately modest: no map, no camera, just reliable *reactive* navigation from cheap, well-understood parts. Simple as it is, this was the beginning of my path into autonomous robotics.

<a id="operation"></a>
## ⚙️ How It Works

- **Driving:** two tracks, each with its own motor.
  - Same speed on both tracks: the robot goes straight.
  - Different speeds: it curves.
  - Opposite directions: it spins on the spot, so it never needs a steering servo.
- **Obstacle ahead:** the front ultrasonic sensor measures the distance in front.
  1. When something is closer than **15 cm**, the robot stops.
  2. It turns one way and measures the free space, then turns the other way and measures again.
  3. It continues in the direction with more room.
- **Walls at the side:** side infrared sensors steer the robot away from a wall it's getting too close to.
- **Carpets and stairs:** floor-facing infrared sensors notice when the floor changes or disappears. The robot then backs up and turns away instead of driving over the edge.

The behaviour is purely reactive: Ambrogio has no memory of where it has been.

<a id="technology"></a>
## 🛠️ Technology and Engineering Decisions

| Technology or component | Role in this build | What I personally did |
| --- | --- | --- |
| Elegoo UNO R3 (Arduino) | Reads sensors, decides, drives the motors | Wrote the navigation firmware |
| L298N dual H-bridge | Direction and PWM speed for each track | Wired one channel per track for differential steering |
| HC-SR04 + `NewPing` library | Front distance measurement | Mounted it in the front face; wrote the "look left / look right" decision |
| IR proximity boards (×4) | Wall detection (2) and stair/carpet edge detection (2) | Placed them in the shell cut-outs and under the front; tuned thresholds with the on-board trimmers |
| Tracked toy chassis | Mechanics and motors | Stripped the original electronics and adapted the shell |

### 🔍 Engineering Spotlight: Why infrared sensors in addition to ultrasound

**Why I used it:** an ultrasonic sensor only sees what is *in front* at bumper height. It can't see a stair drop or a carpet edge right under the tracks.

**Implementation:**
- Cheap IR reflection sensors cover the blind spots.
- Two look sideways at the walls (`mro_dx`, `mro_sx`).
- Two look down at the floor (`sca_dx`, `sca_sx`; *scalini* = stairs).
- Dark carpet reflects much less IR than tiles, so I tuned each board's trimmer to tell "floor present" from "edge/carpet" reliably.

<a id="structure"></a>
## 🔧 Project Structure

```
HC-SR04 (front) ─┐
IR walls (L/R) ──┼──▶ Arduino UNO ──PWM + direction──▶ L298N ──▶ left / right track motors
IR floor (L/R) ──┘
```

<a id="files"></a>
## 📁 File Guide

| File or folder | Why open it? |
| --- | --- |
| [`ambrogio.ino`](ambrogio.ino) | The firmware: pin map, motor helpers, obstacle, wall and stair reactions |
| `project_poster.png` | Project poster |
| `5819073343804608877.jpg`, `5819073343804608878.jpg` | Photos of the robot and its electronics |

> **Note:** in the committed version of `ambrogio.ino`, the sensor reactions are commented out and only "drive forward" is active, which was the state when I was debugging the robot. The full avoidance logic is still in the file.

<a id="setup"></a>
## 🚀 Installation and Setup

**Requirements:** Arduino IDE, the [`NewPing`](https://bitbucket.org/teckel12/arduino-new-ping) library, and the hardware listed below.

1. **Prepare:** wire the following:
   - L298N: pins 8/9 (left track direction), 10/11 (right track direction), 6 and 12 (speed)
   - HC-SR04: trigger on pin 4, echo on pin 5
   - IR sensors: A0–A3
2. **Configure:** to enable autonomous mode, un-comment the logic block in `loop()`. Tune `Tempo_di_rotazione` (turning time) for your chassis.
3. **Run:** upload `ambrogio.ino` and put the robot on the floor.
4. **Verify:** it drives forward, stops about 15 cm from an obstacle, looks both ways and turns towards the freer side.

<a id="photos"></a>
## 🖼️ Project Photos

![Ambrogio from the front: ultrasonic sensor in the face, IR boards in the side cut-outs](5819073343804608877.jpg)

*Front view. The HC-SR04 sits in the centre of the face and the IR boards are visible in the side cut-outs.*

![Inside Ambrogio: Elegoo UNO, L298N driver and IR sensor boards on the stripped chassis](5819073343804608878.jpg)

*With the shell off: the Elegoo UNO and the red L298N driver in the middle, IR boards at the front corners, and the sprung track tensioners.*

<a id="hardware"></a>
## 🧩 Hardware and Components

| Component | Quantity | Function |
| --- | ---: | --- |
| Elegoo UNO R3 | 1 | Microcontroller |
| L298N dual H-bridge | 1 | Motor driver, one channel per track |
| HC-SR04 ultrasonic sensor | 1 | Front obstacle distance |
| IR proximity sensor board | 4 | 2 for side walls, 2 for floor/stair edges |
| Tracked chassis with 2 DC motors | 1 | Differential-drive base |

<a id="authors"></a>
## 👤 Authors and Contributions

- **Luca Hardonk** did the whole project: teardown of the original toy, electronics, wiring, sensor placement and firmware.

<a id="future"></a>
## 🔭 Future Work

The project is **officially retired**. It was a nice and fun experiment, and these are the lessons it left me with.

- **What I learned:**
  - Ambrogio worked well **until I added too many sensors**. The Arduino's on-board regulator couldn't power all the electronics properly and started overheating.
  - That taught me about thermal limits and the power budget of electronics.
  - It also taught me a rule I still use: *when electronic hardware doesn't work, it's usually the wiring, not enough power, or not enough cooling.*
- **What I'd do differently:**
  - Give the sensors and motors their own properly sized regulator instead of relying on the Arduino's.
  - Add wheel encoders for odometry, so the robot can measure its movements instead of turning for fixed times.
