# OrbitControl
# GNC-Py

A 4-stage spacecraft simulator built from scratch in Python, bridging classical orbital mechanics, mission design, and Guidance, Navigation, and Control (GNC).

## Overview

**GNC-Py** models the core physics and engineering behind spaceflight—from propagating orbits under Newtonian gravity and validating trajectories against real NASA ephemeris data, to executing orbital transfers and stabilizing spacecraft attitude with noisy sensors.

## Project Roadmap

- [ ] **Stage 1: Orbital Mechanics & Energy Conservation**
  - Simulate a 2D/3D satellite orbiting Earth under Newtonian gravity.
  - Implement numerical integration (e.g., Euler vs. RK4 / Velocity Verlet) and verify conservation of total specific mechanical energy ($\mathcal{E} = \frac{v^2}{2} - \frac{\mu}{r}$) to validate numerical stability.

- [ ] **Stage 2: Real Ephemeris Validation (NASA JPL Horizons)**
  - Propagate planetary positions and compare simulated trajectories against real-world ephemeris data from NASA's JPL Horizons system.
  - Quantify positional error over time and analyze perturbation effects.

- [ ] **Stage 3: Mission Design & Orbital Transfers**
  - Execute a two-impulse **Hohmann transfer** to raise a satellite from Low Earth Orbit (LEO) to a higher target orbit.
  - Compute $\Delta v$ budgets and transfer times, then extend the solver to plan an interplanetary transfer trajectory to Mars.

- [ ] **Stage 4: Spacecraft Attitude Control (Robotics & PID)**
  - Simulate spacecraft rotational dynamics in 1D/3D.
  - Implement a **PID controller** to autonomously slew and point the spacecraft at a target orientation while filtering noisy gyroscope/sensor measurements.

## Tech Stack

* **Language:** Python 3.x
* **Core Libraries:** `NumPy`, `SciPy`, `Matplotlib`
* **Data Source:** NASA JPL Horizons API / Ephemeris Data
