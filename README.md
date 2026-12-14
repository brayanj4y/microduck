<p align="center">
  <img src="https://github.com/user-attachments/assets/c2f7c245-8217-46a1-8d1e-e0ba967cd969" alt="microduck" width="820">
</p>

<h1 align="center">microduck</h1>

<p align="center">
  <em>a tiny two-legged robot that walks with learned policies.</em>
</p>

<p align="center">
  <a href="https://pollen-robotics.com/microduck"><b>get yours here</b></a> ·
  <a href="docs/robot/cheatsheet.md">cheat sheet</a> ·
  <a href="https://github.com/pollen-robotics/microduck_rl">training the policies</a> ·
  <a href="docs/design/architecture.md">how it works</a> ·
  <a href="CONTRIBUTING.md">contributing</a>
</p>

<p align="center">
  <a href="https://github.com/pollen-robotics/microduck/actions/workflows/ci.yml"><img src="https://github.com/pollen-robotics/microduck/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
</p>

---

**this repo is the duck's brain.** about 25 cm and 800 g of robot, run by a handful of daemons on a
rockchip rk3566: a 50 hz control loop driving fifteen servos from neural policies, the radios and
the camera, and the update machinery that gets new software onto a robot without bricking it.

everything you need to run a microduck is here. **if you want one,
[get yours here](https://pollen-robotics.com/microduck).**

the policies it runs are trained next door, in
**[microduck_rl](https://github.com/pollen-robotics/microduck_rl)** — mujoco and ppo, the sim2real
recipe, and the export to onnx that this repo loads.

## it does things

<table>
<tr>
<td width="50%">
  <video src="https://github.com/user-attachments/assets/356a6011-8e0d-4b28-bda9-da78646583a3" controls width="100%"></video>
</td>
<td width="50%">
  <video src="https://github.com/user-attachments/assets/abfbf250-1b1c-42cb-8430-00267e2b148a" controls width="100%"></video>

</td>
</tr>
<tr>
<td><b>it walks.</b> pick up a gamepad and drive.</td>
<td><b>it rolls.</b> put wheels on, ask for roller mode, and it loads the other brain.</td>
</tr>
<tr>
<td width="50%">
  <video src="https://github.com/user-attachments/assets/7e70c1da-e120-428f-ae0b-f4de62f25984" controls width="100%"></video>
</td>
<td width="50%">
  <video src="https://github.com/user-attachments/assets/3eef63a5-6f84-47cf-90de-e717e6d7f8f0" controls width="100%"></video>
</td>
</tr>
<tr>
<td><b>it picks things up.</b> beak to the floor, one button.</td>
<td><b>it gets back up.</b> knock it over and it stands itself up.</td>
</tr>
</table>

it also sits, kicks a ball, rolls forward on command, and quacks in a voice that is its own.

## where to find things

### you have a duck

| | |
|---|---|
| [cheat sheet](docs/robot/cheatsheet.md) | every `robotctl` command: drive, configure, voice, chorale, theremin, wifi, updates, logs. start here. |
| [gamepad](docs/robot/cheatsheet.md#gamepad-configd) | the full button mapping, and pairing a pad — [once per pad](docs/robot/pair-a-gamepad.md), plus what to do when it will not bond. |
| [`duckctl`](docs/robot/duckctl.md) | the robot from a laptop over bluetooth, with no network and no ssh. |
| [updates](docs/robot/cheatsheet.md#updates-updaterd) | install, roll back, pin. every update is verified, health-gated and reversible. |

### you are building on it

| | |
|---|---|
| [microduck_rl](https://github.com/pollen-robotics/microduck_rl) | where the policies come from: mujoco, ppo, domain randomisation, and the onnx export this repo loads. |
| [how it works](docs/design/architecture.md) | the whole system on one page — the daemons, the bus, how an update reaches a robot — then a page per part. |
| [set up a dev board](docs/robot/install-dev.md) | from a blank board to a robot that takes branch builds. |
| [dev cheat sheet](docs/robot/cheatsheet-dev.md) | branch builds, release candidates, driving from a laptop, and the restart traps after an update. |
| [push your branch](docs/robot/dev-push.md) | build on your machine, install over ssh, about a minute. |
| [the simulated duck](docs/robot/simulation.md) | no robot on the desk? `scripts/duck-sim` runs the real daemons against a body in mujoco — one duck in a window, or four as machines you log into. |
| [CONTRIBUTING.md](CONTRIBUTING.md) | building, testing, layout, conventions, releasing. |
| [docs index](docs/README.md) | everything, including the design pages and the open problems. |

## under the hood

rust, no framework, one workspace. `robotd` owns the control loop and the motor bus; `updaterd`
installs signed releases and rolls them back when a robot comes up unhealthy; `configd` owns wifi
and identity; `btd` is the bluetooth path a phone uses; `padd` reads the gamepad; `mediad` streams
the camera over webrtc; `tofd` serves the depth sensor. they talk over one json-rpc contract on
unix sockets, and every client — the app, the console, the gamepad, your script — sends exactly the
same calls.

the interesting decisions are written down: [`docs/design/`](docs/design/) is why things are the
way they are, and [`docs/project/`](docs/project/) is what has gone wrong and what would close it.

## a note on ducks

no duck was harmed in the making of this robot. several were consulted.
