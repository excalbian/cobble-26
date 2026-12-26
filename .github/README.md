# Cobble 26

Cobble is a six-legged walking robot that I'm building to learn how one works from the ground up. The aim is a small companion that can walk, see, listen and talk, at home or away from it.

The name fits twice: a cobble is a small stone, and to cobble is to put something together by hand.

> **Status: early build.** Cobble doesn't walk yet. The first milestone is one working test leg.

## Where it comes from

Cobble is a fork of [Rocky hexapod](https://github.com/deadpohl/rocky-hexapod) by DeadPohl ([@_deadpohl_](https://www.instagram.com/_deadpohl_)). The mechanical design, robot code, firmware, simulators and AI brain in this repository are his work unless noted below. If you like what you see, support him on [Ko-fi](https://ko-fi.com/deadpohl).

- His README, unchanged: [README.md](../README.md)
- His build guides: [docs/guides](../docs/guides)
- Starting point for this fork: commit `0811cf7` (December 25, 2026)

This is an independent hobby project. DeadPohl doesn't maintain or endorse it, so please don't send him questions about my changes.

## What I plan to change

Nothing here is finished. Boxes get ticked once a change works on the real robot.

**Body**

- [ ] An original octagon shell that clips onto the existing base
- [ ] Cobble's own face on the round screen
- [ ] A light ring that shows listening, thinking and talking
- [ ] Printed mounts for the electronics

**Power and safety**

- [ ] Battery fuse and an easy-to-reach kill switch
- [ ] One battery for everything, with a separate 5 V supply for the Raspberry Pi
- [ ] Battery monitoring, with a controlled sit-down when it runs low
- [ ] Servo controller timeout if the Raspberry Pi stops responding

**Brain**

- [ ] Microphone and wake word on the robot
- [ ] Three brain modes, tried in order: home LLM, cloud API, onboard only
- [ ] macOS support for the home LLM, speech recognition and voice

**Security**

- [ ] Login for the web controls, camera, audio and shutdown

## Build log

- [ ] Run the simulator
- [ ] Print the base
- [ ] Print, wire and calibrate one leg
- [ ] Build and test the power system
- [ ] Assemble all six legs and take the first steps
- [ ] Fit Cobble's own shell and face
- [ ] Add voice, hearing and sight
- [ ] Walk and talk away from home

## Branches

- `main` follows DeadPohl's project without changes.
- `cobble` holds my work.

## Safety

This robot uses a lithium battery and 18 strong servos. It can pinch, short out or start a fire. Until the login work above is done, anyone on the same network can drive the robot and watch its camera, so keep it on a trusted network and never expose it to the internet.

## Licenses

The original licenses still apply, and my changes to his work are shared under the same terms.

| Material | License |
|---|---|
| Code, including the body generator | [PolyForm Noncommercial 1.0.0](../LICENSE.md) |
| 3D models | [CC BY-NC-SA 4.0](../LICENSE-models.txt) |
| Documentation and images | [CC BY-NC 4.0](../LICENSE-docs.txt) |

Required Notice: Copyright (c) 2026 DeadPohl (https://www.instagram.com/_deadpohl_)

None of this may be used commercially without the copyright holder's permission.
