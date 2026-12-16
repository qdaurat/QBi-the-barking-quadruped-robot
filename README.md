# QBi, the barking quadruped robot

![QBi](media/QBi_render.jpeg)

QBi is a small open-source four-legged robot that wanders around, looks for
people with its camera, walks up to them and barks. It was built for harmless
household mischief, and along the way it became a complete small legged-robot
platform: 3D-printed body, a custom power board, Python software on a
Raspberry Pi 5, and a phone app to drive it.

Everything is here: CAD, PCB, software and app, all under the MIT license.

**See it move:** demo videos, and the large CAD files, are in the
[QBi Google Drive folder](https://drive.google.com/drive/folders/1cRaUvhFcz9JPDIa0vom-MsgyJPUMM_sr?usp=sharing).

## The repositories

QBi is split into four repositories. This one is the front page; each part
lives in its own repo with its own README.

| Repository | What's in it | Start here if you want to… |
|---|---|---|
| [**QBi_cad**](https://github.com/qdaurat/QBi_cad) | Mechanical design: STEP and STL files, SolidWorks 2025 source, full bill of materials | print and build the body, or see what to buy |
| [**QBi_ecad**](https://github.com/qdaurat/QBi_ecad) | **QBi_PHAT**, the power HAT for the Raspberry Pi 5 (KiCad 10): schematics, layout, Gerbers, BOM, design and bring-up guides | order, solder and test the board |
| [**QBi_Core**](https://github.com/qdaurat/QBi_Core) | The robot's software in Python: servo bus, inverse kinematics, gait, vision, eyes, safety, the demos | make it walk, see and bark |
| [**QBi_app**](https://github.com/qdaurat/QBi_app) | SwiftUI app for iPhone and Mac: battery, camera view, driving, talking through the robot's speaker | drive it from your phone |

## What's inside

| | |
|---|---|
| Legs | 4 legs × 3 joints = 12 Feetech STS3215 smart servos on one serial bus |
| Brain | Raspberry Pi 5, Ubuntu 24.04 |
| Power | 2S LiPo (7.4 V, 5200 mAh) through the custom QBi_PHAT board |
| Eyes (camera) | Camera Module 3 Wide, person detection with YOLOv8-nano |
| Eyes (face) | Two small OLED displays with animated eyes |
| Other sensors | BNO085 IMU, battery voltage and current monitor |
| Room to grow | Space and a connector for a 2D lidar (e.g. RPLidar C1), and a fifth servo port for another chain, such as a 6-DOF arm on the back. Neither is fitted in this release |
| Voice | USB speaker |
| Body | PLA, printed on a hobby printer (about one 1 kg roll) |
| Cost | About $810 in parts at December 2026 prices, PCB included (see the BOM in QBi_cad) |

## How it works

If you are new to robotics, this is the chain that turns "there's a person"
into "the robot walks up and barks":

1. **See.** The camera streams frames. A neural network (YOLOv8-nano) finds
   people in each frame, about 6–8 times a second on the Pi's CPU.
2. **Track.** A simple tracker locks onto one person, so a passer-by can't
   steal the robot's attention. The person's position in the picture becomes a
   **bearing** (how far left or right) and a rough **closeness** (how big they
   look).
3. **Decide.** A follow behavior turns toward the bearing and walks forward
   until the person looks close enough, then barks. If the person disappears it
   waits, then goes back to searching.
4. **Walk.** A gait engine decides where each foot should be, 50 times a
   second: which legs are on the ground, which one is stepping, and how the feet
   move to go forward, sideways or turn.
5. **Move the joints.** Inverse kinematics turns each foot position into three
   joint angles, and the servo driver sends them to the 12 servos over one
   shared serial wire.
6. **Stay safe.** A hardware button can stop the servos at any moment, and a
   safety monitor watches servo temperatures, servo faults and the battery,
   and cuts torque when something is wrong.

The animated eyes, the speaker and the app all hang off that same loop.

## Build one

1. **Buy the parts:** the BOM is in [QBi_cad](https://github.com/qdaurat/QBi_cad).
2. **Print the body:** STL files in QBi_cad.
3. **Make the board:** order the PCB and the parts, solder, and run the
   step-by-step bring-up guide in [QBi_ecad](https://github.com/qdaurat/QBi_ecad).
4. **Assemble:** step-by-step build instructions and cable drawings are coming
   in **January 2027**. Until then the full CAD assembly shows where everything
   goes.
5. **Install the software:** `./setup.sh` in [QBi_Core](https://github.com/qdaurat/QBi_Core)
   sets up the Pi. Then calibrate the legs and run the demo.
6. **Drive it:** build [QBi_app](https://github.com/qdaurat/QBi_app) for your
   phone or Mac.

## Current limitations

QBi works: it walks, finds people, follows them and barks. It is also a first
version, and these are the known gaps:

- **No URDF yet.** There is no robot model for simulation, so calibration and
  tuning are done by hand on the real robot.
- **The gait needs tuning.** Walking is a hand-tuned crawl (one foot up at a
  time) plus a trot. It works, but it isn't fast or graceful yet.
- **No learned gait.** All motion is classical (gait patterns plus inverse
  kinematics), with no reinforcement learning.
- **The IMU is not used.** The BNO085 is mounted on the PHAT and read, but
  nothing uses it for balance or fall detection yet.
- **No obstacle avoidance.** There is no lidar in this release (the body and
  the board have room for one), so nothing steers around obstacles: when
  following someone, QBi will walk into furniture.

## What can be worked on

Contributions are welcome in every repo: code, app, CAD and electronics. Open an
issue or a pull request in the repo the change belongs to. Some good places to
start:

- **Simulation and learning:** a URDF from the CAD, then simulation and a
  learned (RL) gait.
- **Gait:** tuning, faster and smoother walking, using the IMU for balance.
- **Navigation:** fit a 2D lidar in the space kept for it (the PHAT already has
  the connector), then obstacle avoidance and mapping.
- **Add an arm:** the PHAT's fifth servo port is free for another servo chain,
  for example a 6-DOF arm on the robot's back.
- **Vision:** faster person detection, recognising particular people.
- **Electronics:** a next PHAT revision, for example adding reverse-polarity
  protection.
- **Mechanics:** lighter or stronger parts, easier assembly.
- **App:** new controls, behaviors and sounds.

## Safety

QBi runs on a lithium-polymer (LiPo) battery. LiPo packs can catch fire if
they are damaged, over-charged or over-discharged.

- **Never charge the battery while the robot is running.** Unplug it from the
  robot before charging.
- Charge with a proper LiPo balance charger, and don't leave a charging
  battery unattended.
- Learn the safe handling, charging and storage practices for LiPo batteries
  before using one, at home or in public.
- The board has no reverse-polarity protection: use the keyed XT30 connector
  as designed.
- The first time you run anything new, hold the robot off the ground.

## License

This repository and all four project repositories are under the MIT license, see [LICENSE](LICENSE).
