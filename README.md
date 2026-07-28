<div align="center">

![Sadarghat Simulation Banner](./assets/day-view.png)

# 🚢 Sadarghat Terminal Simulation

**A 2D OpenGL graphics simulation of Dhaka's bustling Sadarghat river port**

[![Status](https://img.shields.io/badge/status-completed-brightgreen)](#-project-abstract)
[![Type](https://img.shields.io/badge/type-academic%20project-blue)](#-project-abstract)
[![Graphics](https://img.shields.io/badge/graphics-OpenGL%20%2F%20GLUT-orange)](#-technical-implementation)
[![License](https://img.shields.io/badge/license-TBD-lightgrey)](#-license)

</div>

---

## 📖 Project Abstract

This project is a graphical simulation of **Sadarghat**, the bustling river port hub of Dhaka, built using the **OpenGL** API. It recreates the chaotic and vibrant atmosphere of the terminal through a multi-layered environment: a city skyline, a functional river terminal with connecting gangways, a busy roadway, and a dynamic river system.

The simulation demonstrates core computer graphics concepts including **geometric modeling, hierarchical transformations, 2D animation logic, and state-based user interaction.**

## 🖼️ Preview

| Day Mode | Night Mode |
|---|---|
| ![Day view](./assets/day-view.png) | ![Night view](./assets/night-view.png) |

## 🎯 Key Features

### 🌗 Day/Night Cycle
- Toggleable state machine that shifts the sky, building windows, and vehicle lighting between day and night palettes
- Building and launch windows glow yellow/orange at night; vehicles render triangular headlights

### 🚦 Traffic & River Dynamics
- Three-lane road with buses, trucks, and cars moving in opposite directions at distinct speeds
- Three large launches (multi-deck ferries) plus smaller country boats drifting in the foreground
- Pedestrians and stationary street sellers with baskets populate the terminal platform

### 🏙️ Procedural City & Terminal
- Procedurally generated skyscraper windows using nested loops instead of hard-coded geometry
- Detailed terminal bridge with a pontoon system and gangways anchored to the riverbank

### 🎮 User Interaction
| Input | Action |
|---|---|
| `P` | Pause — freezes all animation |
| `S` | Start/Resume — restores default speeds |
| `A` / `B` / `C` | Toggle movement of Launch 1 / 2 / 3 |
| Left Mouse Click | Reset the entire scene to its initial state |

## 🧱 Technical Implementation

- **Framework:** GLUT (OpenGL Utility Toolkit), central display loop with timer-based updates
- **Geometric Modeling:** All objects drawn from OpenGL primitives — no external assets
  - `GL_QUADS` / `GL_POLYGON` — buildings, ship hulls, road surfaces
  - `GL_TRIANGLE_FAN` — sun, moon, wheels, seller baskets, passenger heads
  - `GL_LINES` — bridge suspension cables, sun rays
- **Transformation Hierarchies:** `glPushMatrix()` / `glPopMatrix()` isolate independent objects; `glScalef(-1, 1, 1)` mirrors vehicle models for opposite travel directions
- **Animation Loop:** Time-based updates via `glutTimerFunc`, with boundary-wrapping logic so vehicles loop seamlessly across the screen

## 🧩 Development Challenges & Solutions

| Challenge | Solution |
|---|---|
| Coordinate complexity across 20+ moving objects | Hierarchical modeling — objects defined at a local origin, then positioned globally with `glTranslatef` |
| Seamless, endless traffic flow | Boundary-wrapping logic resetting objects once they exit the viewport |
| Flicker/performance with many animated components | Separate timer functions per object type, each with its own update interval |

## 🚀 Future Work

1. **Particle System for Weather** — rain/fog using `GL_POINTS` and randomization to simulate the monsoon season
2. **Collision Detection** — bounding-box logic to stop river vessels from overlapping
3. **Dynamic Lighting** — real OpenGL lighting (`GL_LIGHTING`, `GL_LIGHT0`) instead of simple color-swapping

## 👥 Group Members & Roles

| Member | ID | Role | Module |
|---|---|---|---|
| Ashique Billah | 23-50405-1 | Environment & Architecture Design | City skyline, terminal bridge, environmental layers |
| Sudipto Samadder Dipro | 23-50440-1 | Transportation & Animation | River vessels, road vehicles, traffic animation logic |
| Mehadi Hasan | 23-51151-1 | Logic, Dynamics & Interaction | Day/night cycle, character design, input handling |

## 🚀 Getting Started

```bash
git clone https://github.com/<your-username>/sadarghat-terminal-simulation.git
cd sadarghat-terminal-simulation
# open the project in your C/C++ IDE with OpenGL/GLUT configured
# build and run the executable
```

## 📄 License

TBD.
