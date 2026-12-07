---
layout: project
title: "Happy Baby - Humanoid"
subtitle: "Interactive Humanoid Robot with Magicwave"
image: "images/HappyBaby.jpg"
tags:
  - humanoid
  - vla
  - whole-body control
  - human-robot interaction
  - industrial collaboration
---

## Project Overview

**Happy Baby - Humanoid** is an industrial research collaboration between AiRA Lab and **Magicwave** (since April 2026). Working with the **Unitree R1** humanoid, the team builds a robot that people can simply talk to: it listens, answers by voice, and then acts, either with an expressive gesture or by finding and walking to the object it was asked about.

The project brings together three layers of humanoid intelligence:

- **Conversational interaction**: speech, language models (OpenAI API) and spoken replies for natural dialogue
- **Vision-language-action policies**: language-conditioned manipulation with **NVIDIA GR00T N1.7**, trained in NVIDIA Isaac Sim and deployed on the physical robot
- **Whole-body control**: locomotion balance and upper-body teleoperation tracking with policies trained in **Isaac Lab**, validated in simulation, then deployed on hardware

## Interactive Behaviours

A person speaks to the robot, and it responds with one of the following behaviours:

| Behaviour | What the robot does |
|---|---|
| 👋 Wave | Greets people or says goodbye with a wave and a spoken reply |
| 🤝 Handshake | Extends its hand when asked to shake and answers "Nice to meet you" |
| 🎁 Give a gift | Offers an item to the person on a spoken request |
| ❤️ Heart | Makes a heart gesture when complimented or asked |
| 😎 Cool pose | Strikes a casual pose on request |
| ✊ Determined fist | Raises a fist to show determination |
| 👁️ Describe the scene | Says what it sees in the environment |
| 👉 Find and point | Locates a requested object (e.g. a water jug or fire extinguisher) and points at it |
| 🧭 Find and walk | Locates the requested object with a 2D camera and walks to it, even after the object has been moved |

The robot runs one task at a time: a new movement command pauses search and walking, and the reverse. Gestures run only while the robot is armed and in walking mode; otherwise it answers by voice alone.

## Demonstrations

### Voice interaction, object search and navigation

<div class="video-grid" data-cols="4">
{% include video.html src="images/projects/happy-baby/unitree-r1-m08.mp4" poster="images/projects/happy-baby/unitree-r1-m08.jpg" caption="Scene description: the robot is asked what it sees." %}
{% include video.html src="images/projects/happy-baby/unitree-r1-m09.mp4" poster="images/projects/happy-baby/unitree-r1-m09.jpg" caption="Voice interaction with spoken and gesture responses." %}
{% include video.html src="images/projects/happy-baby/unitree-r1-m10.mp4" poster="images/projects/happy-baby/unitree-r1-m10.jpg" caption="Find and point: the robot locates an object and points at it." %}
{% include video.html src="images/projects/happy-baby/unitree-r1-m11.mp4" poster="images/projects/happy-baby/unitree-r1-m11.jpg" caption="Find and walk: the robot walks to the requested object, even after it is moved." %}
</div>

### GR00T N1.7: language-conditioned number pointing

A vision-language-action policy (GR00T N1.7) receives the head-camera view and a language instruction, then moves a hand onto the requested number, first in simulation and then on the physical robot.

<div class="video-grid" data-cols="2">
{% include video.html src="images/projects/happy-baby/groot-sim-point-4.mp4" poster="images/projects/happy-baby/groot-sim-point-4.jpg" caption="NVIDIA Isaac Sim: pointing to number 4 (head-camera view)." %}
{% include video.html src="images/projects/happy-baby/groot-real-point.mp4" poster="images/projects/happy-baby/groot-real-point.jpg" caption="Physical Unitree R1: left hand pointing to number 3 (head-camera view)." %}
</div>

### Whole-body control

Locomotion and upper-body tracking policies trained in Isaac Lab and deployed on the physical humanoid.

<div class="video-grid" data-cols="2">
{% include video.html src="images/projects/happy-baby/magicwave_1.mp4" poster="images/projects/happy-baby/magicwave_1.jpg" caption="Whole-body control on the physical Unitree humanoid (demo 1)." %}
{% include video.html src="images/projects/happy-baby/magicwave_2.mp4" poster="images/projects/happy-baby/magicwave_2.jpg" caption="Whole-body control on the physical Unitree humanoid (demo 2)." %}
</div>

## Technical Stack

- **Robot**: Unitree R1 humanoid with head camera
- **Learning & simulation**: NVIDIA GR00T N1.7, NVIDIA Isaac Sim, Isaac Lab
- **Interaction**: OpenAI API for dialogue, 2D-camera-based distance estimation for object search and navigation
- **Software**: Python, ROS 2, real-time control on the Unitree platform

## Team Members

- **Nguyễn Việt Anh**: voice interaction, gesture behaviours, object search and navigation, GR00T N1.7 VLA policy
- **Nguyễn Trọng Giáp**: whole-body control, locomotion balance and upper-body teleoperation tracking

## Partner

- **Magicwave** (industrial partner)
