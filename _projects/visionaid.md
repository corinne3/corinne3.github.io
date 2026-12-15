---
title: VisionAId
tagline: Helping blind and visually impaired people find an everyday object, guided by sound.
context: Hackathon · Hack1robo 2026 (Art · AI · Robotics · Cognitive Science), Bordeaux
date: 2026-11-22
team: 4 people
award: Jury Prize, Hack1robo 2026
role: AI developer. Live tests on real devices, the second hardware setup (Windows PC without GPU + Android), technical documentation, English version.
repo: https://github.com/corinne3/VisionAId-en
linkedin: https://lnkd.in/p/eWbWmyVk
arch: [deterministic, edge, ml, eval, local]
patterns: [Computer vision, Edge / on-device, Real-time pipeline, No LLM in the loop]
stack: [Python, YOLOE, DINOv2, Depth Anything V2, D* Lite, Whisper, WebSocket, HTTPS, Android, iPhone]
glance:
  - k: Problem
    v: '"Where is my water bottle?" A blind person needs to find one object in a room, safely.'
  - k: Architecture
    v: 'Phone on the chest streams camera + inertial data to a PC. Multi-process real-time graph: detection → re-identification → depth & pose → occupancy map → path planning → sound guidance.'
  - k: Key decisions
    v: Open-vocabulary detection (no retraining). No LLM in the decision loop. Paths only through areas already seen as free; silence rather than wrong guidance.
  - k: Results
    v: Jury Prize. Reference setup ~0.34 s capture → path; CPU-only PC ~2.2 s, so stop-and-go guidance. ~190 fast tests, simulator with 100 runs per scenario.
  - k: Weak spot
    v: Tested with sighted people only. Sound follows the chest, not the head.
  - k: In hindsight
    v: "Test with blind and visually impaired users, and follow the head rather than the chest."
  - k: Next
    v: Tests with blind and visually impaired users.
---

## Context

Hack1robo 2026, Bordeaux, 20–22 November 2026, organised by the Mnemosyne team (Inria Bordeaux). 🏆 Jury Prize.
Team of four. The project sponsors started VisionAId for their grandmothers, who now have low vision.
This repository is the English version, forked from the team repository, with a second hardware setup.

## Problem

Find an everyday object ("where is my water bottle?") in a room, without sight.
The guidance must be safe, understandable by ear, and work with a phone and an ordinary computer.

## Architecture

```mermaid
flowchart LR
    subgraph Phone["Phone (web page, no app)"]
      CAM["Camera ~10 fps"]
      IMU["Gyro + accel 60 Hz"]
      BTN["'Speak' button"]
    end
    Phone -- WebSocket --> P["Perception<br/>YOLOE detection<br/>+ DINOv2 re-identification"]
    P --> G["Geometry<br/>Depth Anything V2<br/>+ visual-inertial pose"]
    G --> W["World model<br/>floor, occupancy map,<br/>object anchor"]
    W --> PL["Planner<br/>D* Lite, known free areas only"]
    PL --> GU["Guidance<br/>state machine, smoothed direction"]
    GU -- "stereo sound + voice<br/>~20 commands/s" --> Phone
```

- **No app to install**: the phone opens a page served by the PC (HTTPS with a local certificate authority).
- **Open vocabulary**: describe the object in words, no retraining.
- **"My" bottle, not any bottle**: re-identification with reference photos and a colour score.
- **One camera, real 3D**: metric monocular depth, scale corrected by the declared camera height.

## Tech stack

| Layer | Tools |
| --- | --- |
| Detection | YOLOE (Ultralytics), open vocabulary |
| Re-identification | DINOv2 + colour score |
| Depth & pose | Depth Anything V2, visual-inertial pose |
| Planning | Occupancy map, D* Lite |
| Voice requests | Whisper on the PC, or speech recognition on the phone |
| Transport | WebSocket over local HTTPS |

## Results

| | A. Reference | B. Modest hardware |
| --- | --- | --- |
| Hardware | Mac Apple Silicon + iPhone 12 | Windows PC, 8 GB RAM, CPU only + Android |
| Valid paths | ~4 per second | ~0.5 per second |
| Capture → path latency (p50) | ~0.34 s | ~2.2 s |
| Best use | continuous guidance | stop-and-go |

- Jury Prize at Hack1robo 2026.
- ~190 fast tests and a simulator with 100 runs per scenario.

## Trade-offs

| Decision | Alternative rejected | Why |
| --- | --- | --- |
| Deterministic pipeline, no LLM in the decision loop | LLM-driven guidance | Measurable, testable, predictable. |
| Guide only through areas already seen as free | Plan through unknown space | Prefer silence to wrong guidance. |
| Web page on the phone | Native app | Nothing to install. |
| Open-vocabulary detection + re-identification | Train a detector per object | Any object, described in words; "my" object, not any. |
| Stop-and-go mode on CPU-only PCs | Require a GPU | Works on modest hardware, with a clear usage mode. |

## Limits

- Not a safety device: the white cane or guide dog remains essential.
- CPU-only latency (2–3 s) is too high for continuous guidance.
- Sound follows the chest, not the head.
- Without reference photos, two similar bottles are not distinguished.
- Tested with sighted people only.

## Key points

- Real-time multi-process vision pipeline, phone ↔ PC.
- Safety by design: known free space only, silence rather than error.
- Two hardware profiles measured, each with its usage mode.
- Jury Prize.
