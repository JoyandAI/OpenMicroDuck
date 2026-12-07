# OpenMicroDuck

**From assembling your first duck to training your own motions.**

A MicroDuck reproduction and learning entry point · domestic servo adaptation · V2 structure updates · self-trained policies and real-robot validation

[中文](README.md) · [English](README_en.md)

[Start learning](https://www.makerobots.cn/tutorial/openmicroduck) · [Motions and progress](#motions-and-progress) · [V2 structure](#v2-structure-from-build-to-long-term-use) · [Runtime and images](#runtime-and-images) · [Train your own motions](#train-your-own-motions)

![OpenMicroDuck V2: roller-skate version on the left, rubber-sole version on the right](assets/OpenMicroDuck_V2.jpg)

V2 hardware photos. V2 structure changes are listed below.

**About 25 cm · 15 DoF · HD-1910 servos · Radxa ZERO 3W · 9 public models**

## What we are doing

OpenMicroDuck is an independent community reproduction of Hugging Face / Pollen Robotics **MicroDuck**, and a learning path from hardware assembly and onboard software through reinforcement learning. We publish the structures, parts, runtime adaptations, and training experience that we have actually validated, so more people can build a biped and keep adding new motions.

The focus is **lower hardware cost and sourcing friction, a better print-and-assemble experience, and a reproducible training and sim-to-real loop**. Tutorial: [Makerobots · OpenMicroDuck from start to practice](https://www.makerobots.cn/tutorial/openmicroduck).

| Project / resource | Role | Where to start |
| --- | --- | --- |
| **OpenMicroDuck (this repo)** | Whole-robot reproduction: CAD, printed parts, structure updates, BOM, wiring docs, and public models | [Hardware docs](docs/README.md) · [BOM](docs/bom.md) · [Structure](docs/structure.md) |
| **[microduck](https://github.com/JoyandAI/microduck)** | Onboard runtime: sensors, policies, servos, plus gamepad and control clients | [Source and notes](https://github.com/JoyandAI/microduck) · [Architecture notes in this repo](docs/architecture.md) |
| **[microduck_rl](https://github.com/JoyandAI/microduck_rl/tree/develop)** | RL training on a PC / GPU: simulation, PPO, actuator modeling, evaluation, and ONNX export | [Training and sim inference](https://github.com/JoyandAI/microduck_rl/blob/develop/docs/02-%E8%AE%AD%E7%BB%83%E4%B8%8E%E4%BB%BF%E7%9C%9F%E6%8E%A8%E7%90%86.md) |
| **Zero Robot HAT / imu_to_servo** | Hardware interconnect and body attitude: the HAT ties the SBC, servos, and audio; the IMU board puts body pose on the control bus | [Main controller](docs/main_controller.md) · [Servos and bus](docs/servo.md) · [imu_to_servo protocol](imu_to_servo-dev-0.4.0.md) |

**Path:** [tutorial](https://www.makerobots.cn/tutorial/openmicroduck) → [buy parts](docs/bom.md) → [print and assemble](docs/structure.md) → [flash an image](#runtime-and-images) → [deploy existing policies](policies/README.md) → [train new motions](#train-your-own-motions).

## Motions and progress

The OpenMD policies we publish were trained by this team, after several structure iterations and real-robot checks. The training repo currently publishes **9 ONNX models (including 2 teacher models)**. The table lists both released models and real-use limits; see the clips for how they look on hardware.

| Roller skating | Walk, front view |
| --- | --- |
| ![OpenMicroDuck roller skating on hardware](assets/demos/roller-skating.gif) | ![OpenMicroDuck walking, front view](assets/demos/walk-front.gif) |
| [Full skating video ↗](https://www.bilibili.com/video/BV11mk4zVEWt/) | [Full walking video ↗](https://www.bilibili.com/video/BV1bcxh6PE4x/) |
| Sit / stand | Forward roll |
| ![OpenMicroDuck sitting and standing](assets/demos/sit-stand.gif) | ![OpenMicroDuck forward roll](assets/demos/roll-front.gif) |
| Head shake | More real-robot training clips |
| ![OpenMicroDuck head shake](assets/demos/head-shake.gif) | ![OpenMicroDuck National Day training results; click through for the video](assets/demos/training-highlights-square.jpg) |

| Motion | Status | Model / notes |
| --- | --- | --- |
| **Walk / stand** | Released | [OpenMD_v2_walk.onnx](https://github.com/JoyandAI/microduck_rl/blob/develop/policies/OpenMD_v2_walk.onnx), V2 VelStand policy; the reference config has no separate stand slot |
| **Fast run** | Released | [OpenMD_v2_fast_run.onnx](https://github.com/JoyandAI/microduck_rl/blob/develop/policies/OpenMD_v2_fast_run.onnx), FastRun task policy |
| **Ground pick** | Released | [OpenMD_v2_ground_pick.onnx](https://github.com/JoyandAI/microduck_rl/blob/develop/policies/OpenMD_v2_ground_pick.onnx), bends to the floor; actual grasp depends on the object and contact |
| **Left kick** | Released | [OpenMD_v2_kick_left.onnx](https://github.com/JoyandAI/microduck_rl/blob/develop/policies/OpenMD_v2_kick_left.onnx), left-kick policy |
| **Right kick** | Released | [OpenMD_v2_kick_right.onnx](https://github.com/JoyandAI/microduck_rl/blob/develop/policies/OpenMD_v2_kick_right.onnx), right-kick policy, reference duration 0.5 s |
| **Forward roll** | Released | [OpenMD_v2_roulade.onnx](https://github.com/JoyandAI/microduck_rl/blob/develop/policies/OpenMD_v2_roulade.onnx), reference duration 1 s |
| **Sit / stand up** | Released | [OpenMD_v2_sitstand.onnx](https://github.com/JoyandAI/microduck_rl/blob/develop/policies/OpenMD_v2_sitstand.onnx), SitStand task policy |
| **Walk teacher** | Released | [OpenMD_v2_walk_teacher.onnx](https://github.com/JoyandAI/microduck_rl/blob/develop/policies/OpenMD_v2_walk_teacher.onnx), Velocity-task teacher for training |
| **Stand-up teacher** | Released | [OpenMD_v2_stand_teacher.onnx](https://github.com/JoyandAI/microduck_rl/blob/develop/policies/OpenMD_v2_stand_teacher.onnx), StandUp-task teacher for training |
| **Roller skating** | Real-robot demo published | Printable replacement skates |

Get models from **[microduck_rl · develop/policies](https://github.com/JoyandAI/microduck_rl/tree/develop/policies)**. Deployment parameters and model traits follow [manifest.json](https://github.com/JoyandAI/microduck_rl/blob/develop/policies/manifest.json); check files against [SHA256SUMS](https://github.com/JoyandAI/microduck_rl/blob/develop/policies/SHA256SUMS) after download. The left-kick model is marked in the manifest as not baking observation normalization; confirm that path when you wire it in. Structure, servos, zero pose, and runtime config must match the model. Old deployment parameters do not drop onto V2 models.

## V2 structure: from build to long-term use

Released 2026-12-04.

These changes come from batch customer feedback on assembly, cooling, strength, and maintenance. The goal is a duck that is easier to build and easier to keep using. Version diffs, printing, and assembly details are in **[structure notes](docs/structure.md)**.

| Change | Why | Preview |
| --- | --- | --- |
| **HD-1910 servo fit** | Much lower cost than the import-servo path, with better performance and stable supply; mating geometry updated for the servo body. Model and price: [BOM](docs/bom.md) | ![HD-1910 servo rear mating geometry](docs/assets/structure/1910-rear.png) |
| **Top vents and fan mount** | Extra vents in the top shell plus a 2006 fan mount for head cooling | ![V2 head vents and fan mount](docs/assets/structure/top-head-opt.png) |
| **Metal at load-bearing joints** | Upper-leg stiffener and trunk base switched to 1 mm aluminum sheet | ![V2 aluminum upper-leg stiffener and trunk base](docs/assets/structure/metal-plates.png) |
| **Rubber soles that install cleanly** | Foot geometry for 30 mm wide, 1 mm thick sole pads, easier to buy, fit, and replace | ![Sole geometry for stick-on pads](docs/assets/structure/foot-opt.png) |
| **Printable replacement skates** | Fits the current ankle, with easier hub and tire install for printing, swaps, and extra play styles | ![Updated printable roller skate](docs/assets/structure/roller-blade-opt.png) |

The skate work continues from V1. Together with V2 cooling, sheet metal, and soles, it is the current structure. Changing structure or soles changes mass distribution and contact, so training and real-robot checks need to follow.

## Runtime and images

**`microduck` is the onboard runtime; `microduck_rl` is the training environment.** Training runs on a CUDA GPU PC. Exported ONNX files run on the robot; on a Radxa ZERO 3W the policy runs on CPU at **50 Hz**.

`robotd` owns motors and policy. Control clients and gamepads send commands through the runtime; camera, audio, and network sit in companion services. Console usage and APIs follow the installed version: [runtime repo](https://github.com/JoyandAI/microduck) · [architecture](docs/architecture.md).

### Image downloads

Images save setup time for the OS and runtime. Pick **V1 or V2** to match the hardware. Do not mix boards that only look similar by name.

| Version | Hardware | Changes |
| --- | --- | --- |
| **[20261204](https://pan.baidu.com/s/1v2Ji_1iqongJAC5xyXZ_ew?pwd=mux1)** | V2 | 1. Base image: biped parent image updated; robotd, robotctl, and padd moved to Pollen 0.23.2 and adapted on this machine; webd also at 0.23.2; control protocol aligned with official API 72<br>2. Wi-Fi setup: extra fallback so a bad password or a network switch does not leave the robot unreachable; 8090 top-right now links into the 8088 network-change page<br>3. 8090 calibration page: extra features removed to cut ambiguity; in follow-hardware mode the 3D model joints track the real duck<br>4. 8090 people-follow: only after entering walk<br>5. 8090 control: map follow (experimental)<br>6. 8090 control: emotion play — happy, curious, angry, shy, surprised, sleepy; console and Xiaozhi voice can trigger the matching motion and call<br>7. 8090 idle button: when still, the duck looks around, tilts its head, and occasionally yawns<br>8. 8090 diagnostics and model page: maintenance lock, speed range, IMU per-minute stats, model-file checks<br>9. Battery remaining-% curve retuned from real use |
| **[20261202](https://pan.baidu.com/s/13PMGvhdZKKWLgIlXS8dElA?pwd=di76)** | V2 | 1. Wi-Fi setup: Chinese SSIDs; wrong password falls back to the last network; setup UI cleaned up<br>2. 8090 tutorial page<br>3. 8090 control: custom call sounds<br>4. 8090 control: short call also opens the beak<br>5. 8090 control: long call also raises the head and opens the beak<br>6. 8090 control: pick-up (beak closed) and left kick<br>7. Camera shown landscape and can fill the screen; hardware: camera rotated 90° clockwise; only the V2 head-shell kit with fan supports this<br>8. Xiaozhi voice commands (experimental; add the device in the Xiaozhi console): roll, sit/stand, left kick, right kick, pick up, short call, long call, forward, back, turn left, turn right<br>9. 8090 people follow (experimental) |
| **[20261127](https://pan.baidu.com/s/1gQkW-uEau6MUlXS1OAmokQ?pwd=mimf)** | V1 | 1. 8090 8×8 ToF view<br>2. 8090 Xiaozhi<br>3. Duck call split into short and long<br>4. AP-direct mode: outdoors with no Wi-Fi the board raises a `microduck*` hotspot; browse `10.42.0.1:8090` after joining (the board itself has no upstream network in this mode)<br>5. Video encode moved from software to hardware<br>6. 8090 system resources and system info shown with battery<br><br>If Xiaozhi will not connect or will not speak a code, run in SSH:<br>`sudo rm -f /opt/duck-xiaozhi/data/config/efuse.json && sudo systemctl restart duck-xiaozhi`<br>After reboot it mints a new identity from the MAC, speaks its own code, and binds to your account. |
| **[20261124](https://pan.baidu.com/s/1HQJXOpBDvncy6_6_ieOL-Q?pwd=igf4)** | V1 | 8090 layout (camera fullscreen); remaining battery % and SoC temperature; calibration page 3D model to show which servo; landscape control button so a phone can act as a remote; find the board IP over Bluetooth |

After flashing you still need Wi-Fi, servo and IMU calibration, and a policy/config check for the actual hardware. An image does not replace whole-robot calibration.

## Train your own motions

**Every public OpenMD model was trained here and can be trained again.** After several structure iterations we kept checking HD-1910 actuator fit, sim physics, and real-robot deploy, and built a path that produces stable motions and sim-to-real transfers. The training notes publish the flow and the parameters that matter so you can move from ready-made models to your own.

| Step | Work | Guide |
| --- | --- | --- |
| **1. Match the real robot** | Check structure version, mass / CoM / inertia, joint zeros, foot contact, and HD-1910 actuator parameters | [BAM parameters](https://github.com/JoyandAI/microduck_rl/tree/develop/vendor/bam/bam/params/hd1910) |
| **2. Train an OpenMD task** | Matching MJCF, task config, and PPO; record source version, seed, config, and checkpoints | [Training and sim inference](https://github.com/JoyandAI/microduck_rl/blob/develop/docs/02-%E8%AE%AD%E7%BB%83%E4%B8%8E%E4%BB%BF%E7%9C%9F%E6%8E%A8%E7%90%86.md) |
| **3. Evaluate in sim and export ONNX** | Replay candidates, check stability and motion, then export for the runtime | [Training repo](https://github.com/JoyandAI/microduck_rl/tree/develop) |
| **4. Validate on hardware and iterate** | Align observation order, action scale, gains, and filtering; check diffs from structure, power, and contact | [Existing models and deploy params](policies/README.md) · [Hardware clips](#motions-and-progress) |

Reproducing a given run needs that run’s source, config, and init checkpoint. Existing ONNX is for deploy and comparison; continuing PPO needs a compatible `.pt` checkpoint. Current VelStand retraining also uses a teacher model; see the retraining guide. **Sim quality, published weights, and the result on each real robot need separate checks.**

## Community

Share builds, training results, issues, and new motions. File [Issues](https://github.com/JoyandAI/OpenMicroDuck/issues) or scan the WeChat group QR.

<!-- Keep this as HTML img width="50%" centered. Do not convert back to Markdown ![](), or GitHub will show it at 100%. -->
<p align="center">
  <img src="assets/wechat_group_qrcode.jpg" width="50%" alt="OpenMicroDuck WeChat group QR code">
</p>

## Hardware and more docs

[Full BOM](docs/bom.md) · [Structure and printing](docs/structure.md) · [Architecture](docs/architecture.md) · [Main controller](docs/main_controller.md) · [Servos](docs/servo.md)

BOM and lab extras below.

### BOM

Specs, quantities, version diffs, and printed-part lists are in **[docs/bom.md](docs/bom.md)**.

| Part | Model | Spec | Qty | Reference price and link |
| --- | --- | --- | --- | --- |
| Servo | **Feetech HD-1910-C001** | Constant-force coreless servo, 4–8.4 V, stall torque 12 kg·cm | 15 | [118](https://item.taobao.com/item.htm?id=1014620157895&mi_id=0000xBjtqiNSYJUq7QGMPpbYwmNEROqnEVZwYJWi5M4hP3Q&skuId=6133422044091&spm=a21n57.shop_search.0.0.18263d65wuqx4I) |
| Main board | **Radxa ZERO 3W** | RK3566, 2 GB RAM, Wi-Fi, no eMMC, pin-header version | 1 | [309](https://item.taobao.com/item.htm?id=763812025816&mi_id=0000uT5x0cTXxWeiB08JXVyTWI8UsD7hlB5D9f1engmhabY&spm=tbpc.boughtlist.suborder_itemtitle.1.2b562e8dNOWpmj&skuId=6066053424678) |
| SD card | MicroSD / TF | 32 GB, A1 or better | 1 | 60–100 |
| Zero Robot HAT | | AMP2.0 3P compatible, for Feetech HD-1910. Speaker and microphone connectors changed to XH-1.25 | 1 | [228](https://item.taobao.com/item.htm?abbucket=0&id=1090876838510&mi_id=0000ZS5hbUuCFijZNBh6Wm1foqfNFOfbMtdJPq5ofUGb8g8&ns=1&skuId=6311561534333&spm=a21xtw.29978516.product_shelf.11.7a1573ecGsriLO&xxc=taobaoSearch) |
| IMU-to-servo board | | LSM6DSV16X, AMP2.0-3P, power pass-through included | 1 | [158](https://item.taobao.com/item.htm?abbucket=0&id=1090873750118&mi_id=0000GbQT_tQe9YyNB1BGCyB_worUMn9XTHC7XOhnoTa6T74&ns=1&skuId=6311743311265&spm=a21xtw.29978516.product_shelf.12.7a1573ecGsriLO&xxc=taobaoSearch) |
| Camera | IMX219 with FPC cable | 8 MP | 1 | |
| Structure | PLA [+ TPU] FDM 3D print | Use TPU for the foot pads, or add a silicone pad under the sole, if you can | 1 | - |
| Bearing | 6700K | 10 × 15 × 3 | 3 | [2](https://item.taobao.com/item.htm?id=1084278550250&mi_id=0000IFo09JQwrF2qO5b7uhalH5jN7IxahG44rLmmvDEeCC8&skuId=6303412790720&spm=a21xtw.29978518.0.0&xxc=shop) |
| Bearing | ET2216 | 16 × 22 × 4 | 11 * | [3.5](https://item.taobao.com/item.htm?id=1084278550250&mi_id=0000IFo09JQwrF2qO5b7uhalH5jN7IxahG44rLmmvDEeCC8&skuId=6303412790721&spm=a21xtw.29978518.0.0&xxc=shop) |
| Fasteners | Screws | M2, M2.3 self-tapping | as needed | |
| Microphone | Silicon mic on the HAT | | 1 | |
| Speaker | 3525 cavity speaker | | 1 | |
| Battery | 7.4 V 3500 mAh 2S Li-ion pack | 18650, 2 in series, 2C, XH2.54 2P male | 1 | [48.9](https://item.taobao.com/item.htm?id=585852453584&mi_id=0000zeSmMUkUHskP6x88HRHh6m6PNRO0ZnSVYlrEaGHAW4g&spm=tbpc.boughtlist.suborder_itemtitle.1.34c22e8dbHwgTb) |

\* The ET2216 count of 11 is the joints that actually carry load and reduce friction. Another 10 joints have a bearing seat that does not support rotation or reduce friction. If you print the original Pollen parts and want the structure to match the original MicroDuck simulation, buy the full set of 14 bearings.

### Development extras

These are for bench debugging. They are not required on every robot.

| Part | Model | Spec | Qty | Reference price and link |
| --- | --- | --- | --- | --- |
| Servo driver | Waveshare serial-bus servo driver | Type-C | 1 | |
| Servo power adapter | 7.5 V servo adapter | 7.5 V 6 A, DC 5.5×2.1 plug | 1 | - |
| Main-board power adapter | USB-PD adapter | A Type-C PD adapter is enough; confirm 5 V at 2 A or more | 1 | - |
| Data cable | USB Type-C to Type-A, or Type-C to Type-C | 0.5–1.5 m | 1 | |
| Micro-HDMI cable | Micro-HDMI to HDMI | ~1.5 m | 1 | |
| Card reader | MicroSD reader | USB 2.0 is enough; skip this if the laptop already has one | 1 | |

## Architecture

The software follows the same loop as MicroDuck: offline PPO produces an ONNX, the board runs it at **50 Hz**, and the contract is **61-D observation → 14-D action**. The hardware is replaced with publicly fabricable domestic parts. Changing the servo means retraining; the official ONNX is not a drop-in gait.

![OpenMicroDuck hardware modules (planned)](docs/diagrams/hw-openmicroduck.svg)

Part selection, servo wiring, processes, and the control loop are in **[docs/README.md](docs/README.md)** ([architecture](docs/architecture.md) · [main controller](docs/main_controller.md) · [servos](docs/servo.md)).

## Roadmap


| Milestone | Date      | Goal                                                                  | Status                         |
| --------- | --------- | --------------------------------------------------------------------- | ------------------------------ |
| M1        | 2026-09   | Full assembly, RL walking check, desktop debug version frozen         | Done                           |
| M2        | 2026-10   | Integrated robot frozen; bilingual tutorials published                | Done                           |
| M3        | 2026-11 ~ | Production version; ecosystem growth: skill packs and compatibility | Industrial design in progress |


An open-source project is not measured by small-batch unit counts, but by reproduction success rate and developer experience. Every milestone is reviewed in public; test data and issue lists are fully open.

## Get involved

Every level of contribution matters:

1. **Follow** — Star this repo, join the community (Discord / Bilibili / WeChat groups), follow the progress and spread the word
2. **Docs** — Write and translate bilingual tutorials
3. **Reproduce** — Print, assemble, file Issues on tolerances and interference; reproduction data is the hardest currency of open hardware
4. **Create** — Skill packs, appearance remixes, training-pipeline improvements
5. **Co-build** — Core-module PRs; join the maintainer committee and shape the technical direction together

See `CONTRIBUTING.md` (coming soon).

## Why we built it

**Lower the barrier.** The core technology of bipedal robots is not as distant as it seems — but imported servo kits costing thousands of yuan, closed-source structures, and scattered tutorials keep too many people out. We took every piece apart, validated it, and re-implemented it with an affordable domestic supply chain, then opened everything: a main board that only needs RK3566-class compute, a battery pack that is safe and removable, and structures you can make on a single 3D printer.

**Grow the ecosystem.** We hope more supply-chain partners will join in — servos, main boards, batteries, 3D-printing and injection-molded structures. The compatibility matrix is public; equivalent parts from any manufacturer can be adapted. Competition happens on open standards, and the whole ecosystem benefits.

**Spark more creativity.** What a duck can do should not be defined by us. Re-skin it, even change its form, write a new skill, tune a new gait, add a sensor — we look forward to more developer remixes, and to uses we could never imagine. What you create is not just a robot duck; it is the starting point of the next interesting, valuable product.

## Licenses


| Content                            | License    |
| ---------------------------------- | ---------- |
| Hardware drawings, PCB, BOM        | CERN-OHL-S |
| Software stack, training environment | Apache-2.0 |
| Tutorials & docs                   | CC BY-SA   |


## Acknowledgements

This project is inspired by MicroDuck from Hugging Face / Pollen Robotics and reuses their publicly available training ecosystem. Once again, our thanks to the MicroDuck team for their pioneering work and open spirit — without them, this project would not exist. OpenMicroDuck is an independent community open-source project with no affiliation to Hugging Face or Pollen Robotics.
