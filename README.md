# Vtol-EDF-Project

> **Project Status:** Concept & CAD Feasibility Study (Reutlingen University Project)  
> *Note: This project was pitched as a feasibility study at Reutlingen. Due to the lack of an available supervising professor to oversee the manufacturing and flight-testing phases, the physical build was not carried out. However, a complete and mechanically coherent 3D CAD assembly was designed to validate the architecture.*

---

## 📋 Overview

**Vtol-EDF-Project** is a compact, coaxial **Electric Ducted Fan (EDF) Vertical Take-Off and Landing (VTOL)** drone concept. Inspired by thrust-vectoring ducted-fan platforms (such as the *Sprite* or *X-Fury* / *F-35* lift-fan architectures), the goal was to achieve stable hovering and agile attitude control using a single central propulsion unit combined with active aerodynamic control vanes.

---

## 📸 CAD Views & Architecture

### Full 3D Assembly
<p align="center">
  <img src="vtol1.png" alt="Full 3D Assembly" width="60%" />
</p>

### Cross-Section & Exploded Views
<p align="center">
  <img src="cuted.png" alt="Cross-Section View" width="48%" />
  <img src="exploded.png" alt="Exploded View" width="48%" />
</p>

---

## 🛠️ CAD Architecture & Design Highlights

The 3D assembly demonstrates a self-contained, balanced mechanical layout designed for 3D printing and rapid prototyping:

- **Propulsion & Internal Airflow (`vtol1.png`, `cuted.png`):**
  - High-efficiency **Electric Ducted Fan (EDF)** unit housed inside an aerodynamic intake shroud with a contoured inlet lip to maximize static thrust and reduce tip vortices.
  - Central nose cone / spinner and tailcone fairing to streamline incoming and exhaust airflow around the motor hub.
  - Dedicated internal wire channels routing motor power leads cleanly through the central stator/cone structure.
- **Power Distribution & Balance (`vtol1.png`, `exploded.png`):**
  - **Three symmetrically mounted battery packs** (120° radial spacing around the outer shroud) to keep the Center of Gravity (CoG) strictly aligned with the vertical thrust axis while maximizing flight time.
  - Integrated external cable routing channels along the upper duct wall.
- **Thrust Vectoring & Attitude Control (`cuted.png`, `exploded.png`):**
  - **Three micro-servos** mounted radially at 120° around the lower fuselage collar.
  - **Three articulated control vanes (fins)** positioned directly inside the EDF exhaust stream and meeting at a central pivot hub to provide pitch, roll, and yaw (anti-torque) stabilization without requiring additional rotors.
  - Structural lower skirt shielding the servo linkages and acting as landing legs.

---

## 🎯 Feasibility & Engineering Takeaways

Even though the project stopped after the pitch and CAD phase, the study validated several key engineering points:
1. **Mass Centering:** Distributing the LiPo batteries radially around the upper shroud solves the typical high-CoG instability of single-ducted VTOLs.
2. **Torque Compensation:** Using three independent exhaust vanes at 120° allows full 3-axis control (pitch, roll, and counter-torque yaw) from a single EDF.
3. **Modular Manufacturability (`exploded.png`):** Separated into an upper intake duct, rotor/motor assembly, radial battery packs, central servo collar, and lower control vanes suitable for FDM/SLA 3D printing.

---

## 📂 Repository Contents

- `README.md` — Project documentation and feasibility overview.
- `vtol1.png` — Isometric view of the complete VTOL assembly.
- `cuted.png` — Longitudinal cross-section showing internal airflow path, motor core, wiring channel, and vane pivot hub.
- `exploded.png` — Exploded view illustrating component modularity and assembly sequence.
- `/CAD` *(optional)* — Source 3D assembly files.

---

## 🎓 Context

Developed as part of an engineering project pitch at **Reutlingen University** (*Hochschule Reutlingen*).
```[cite: 14, 15, 16]
