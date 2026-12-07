---
layout: project
title: "Trustworthy embodied intelligence"
subtitle: "Trustworthy Embodied General Intelligence"
image: "images/AIR Master Plan.png"
tags:
  - robotics
  - safety
  - foundation-model
  - sim-to-real
---

## Project Overview

This project develops **trustworthy embodied intelligence** for real-world robotics, with safety, robustness, and reliability as first-class design goals.  
Instead of optimizing only for task completion, we build systems that can reason, act, and recover under uncertainty while respecting explicit safety constraints.

Our framework combines **robotic foundation models**, **learning-enhanced safe control**, and **formal verification** so that perception, decision-making, and low-level control are aligned in a single dependable stack.

![AI-Robotics Kickoff](../images/AIR_kickoff.jpg)

## Master Plan & Research Tracks

The AI-Robotics master plan is organized around two tightly coupled research tracks:

- **Track 1 – Trust & Verified Control**  
  - Robust and adaptive baseline control to handle disturbances and model uncertainty  
  - Safe constraints and shielding to enforce hard safety limits  
  - Learning-enhanced safe control that learns residuals while preserving guarantees  
  - Verification and certificates (e.g. Lyapunov functions) for provable stability and safety

- **Track 2 – Robotic Foundation Model**  
  - Data collection and teleoperation datasets under the **LeRobot** framework  
  - Imitation and reinforcement learning with modern policies (e.g. diffusion policies, ACT, openVLA)  
  - Multi-task, cross-embodiment and language-conditioned policies  
  - Unified world models combining physics and semantics for long-horizon reasoning

These tracks jointly support our long-term goal of **Trustworthy Embodied General Intelligence**.

![AI-Robotics Master Plan](../images/AIR Master Plan.png)

## Key Research Areas

- **Embodied Intelligence Models**: Multimodal perception and policy learning for generalizable robot behaviour  
- **Learning-Enhanced Safe Control**: Combining classical control with learning-based components under safety constraints  
- **Diffusion-Based Trajectory Generation**: Learning smooth, robust trajectories for multi-agent formation navigation
- **Sim-to-Real & Cross-Embodiment Transfer**: Policies that generalize across different robot platforms and environments  
- **World Models & Long-Horizon Planning**: Modeling dynamics and semantics to support predictive, explainable behaviour  
- **Human-Robot Interaction**: Intuitive interfaces for collaboration with non-expert users

## Research Highlights

### Dynamic Tool Manipulation

*Simulation + learning*

A learned model predicts a flexible rod's endpoint response from sparse visual markers, and sampling-based MPC uses it to bring the tool tip beyond its quasi-static reach. Instead of treating the tool's flexibility as a disturbance, the controller exploits the rod's passive dynamics, so a robot-held flexible tool can reach targets that a slow, quasi-static motion cannot.

{% comment %}
  Video slot: put the video file in images/projects/dynamic-tool/ and remove this comment wrapper.
  <div class="video-grid" data-cols="2">
  {% include video.html src="images/projects/dynamic-tool/dynamic-tool.mp4" poster="images/projects/dynamic-tool/dynamic-tool.jpg" caption="Sampling-based MPC with a learned endpoint model drives the flexible tool tip beyond its quasi-static reach." %}
  </div>
{% endcomment %}

*Team: Nguyễn Trọng Giáp, Trương Quốc Chiến*

## Robotic Platforms

Our research is deployed on a diverse set of platforms:

- **YOR** – long-term platform for large-scale data collection and manipulation  
- **SO101-ARM** – available robotic arm for manipulation and control experiments  
- **Drone** (optional) – aerial robotics for perception and planning under dynamics constraints  
- **SOLO-12** – quadruped platform for locomotion and whole-body control  
- **Soft / Continuum Robots** – in-progress platforms for compliant manipulation  
- **Inverted Pendulum** – available benchmark for fast prototyping of safe and verified control

## Team Members

### Faculty

- **Thầy Nguyễn Thái Minh Tuấn**  
- **Thầy Nguyễn Thái Tất Hoan**  
- **Thầy Phạm Thanh Chung**  
- **Thầy Trương Quốc Chiến**

### Student Members

{% capture col1 %}
- Nguyễn Minh Tường
- Nguyễn Đình Hải
- Nguyễn Trọng Giáp
- Vũ Minh Đức
- Nguyễn Việt Anh
- Đồng Anh Quốc
{% endcapture %}

{% capture col2 %}
- Phạm Bá Long
- Trần Ngọc Thưởng
- Vương Đức Minh
- Phạm Ngọc Khánh
- Đinh Bảo Sơn
{% endcapture %}

{% capture col3 %}
- Lê Anh Đức
- Nguyễn Hải Đăng
- Trần Bình Minh
- Lê Nguyễn Ngọc Vũ
- Đặng Tuấn Anh
- Lê Tiến Đạt
{% endcapture %}

{% include cols.html col1=col1 col2=col2 col3=col3 %}

## Publications

- Do, H. Q., Truong-Quoc, C., & Tran, Q. V. (2026). **Multi-agent Formation Navigation Using Diffusion-Based Trajectory Generation: Experimental Comparisons**. *Robotics and Mechatronics, Proceedings of ISRM 2026, Mechanisms and Machine Science, vol. 213*, 188-195. DOI: [10.1007/978-3-032-29469-2_19](https://doi.org/10.1007/978-3-032-29469-2_19)
- Ngoc, V. L. N., Truong-Quoc, C., & Nguyen-Thai, M.-T. (2025). **Exploring PD Control Effects on the Basins of Attraction in Segway Dynamics**. *Proceedings of the 8th International Conference on Engineering Mechanics and Automation (ICEMA 2025), Hanoi, November 14-15, 2025*. DOI: [10.15625/vap.2026.0011](https://doi.org/10.15625/vap.2026.0011)
