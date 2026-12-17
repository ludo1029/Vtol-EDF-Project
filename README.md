# Vtol-EDF-Project

> **Project Status:** Concept & CAD Feasibility Study (Reutlingen University Project)  
> *Note: This project was pitched as a feasibility study at Reutlingen. Due to the lack of an available supervising professor to oversee the manufacturing and flight-testing phases, the physical build was not carried out. However, a complete and mechanically coherent 3D CAD assembly was designed to validate the architecture.*

---

## 📋 Overview

**Vtol-EDF-Project** is a compact, coaxial **Electric Ducted Fan (EDF) Vertical Take-Off and Landing (VTOL)** drone concept. Inspired by thrust-vectoring ducted-fan platforms (such as the *Sprite* or *X-Fury* / *F-35* lift-fan architectures), the goal was to achieve stable hovering and agile attitude control using a single central propulsion unit combined with active aerodynamic control vanes.

  <p align="center">
  <img src=vtol1.png />
</p>

---

## 🛠️ CAD Architecture & Design Highlights

The 3D model (`vtol1.png`) demonstrates a self-contained, balanced mechanical layout designed for 3D printing and rapid prototyping:

* **Propulsion (Top Section):**
  * High-efficiency **Electric Ducted Fan (EDF)** unit housed inside an aerodynamic intake shroud with a contoured inlet lip to maximize static thrust and reduce tip vortices.
  * Central nose cone / spinner to streamline incoming airflow into the rotor blades.
* **Power Distribution & Balance (Mid-Upper Section):**
  * **Three symmetrically mounted battery packs** (120° radial spacing around the outer shroud) to keep the Center of Gravity (CoG) strictly aligned with the vertical thrust axis while maximizing flight time.
  * Integrated cable routing channels along the outer duct wall.
* **Thrust Vectoring & Attitude Control (Lower Section):**
  * **Three micro-servos** mounted radially at 120° around the lower fuselage.
  * **Three articulated control vanes (fins)** positioned directly inside the EDF exhaust stream to provide pitch, roll, and yaw (anti-torque) stabilization without requiring additional rotors.
  * Structural lower skirt shielding the servo linkages and acting as landing legs.

---

## 🎯 Feasibility & Engineering Takeaways

Even though the project stopped after the pitch and CAD phase, the study validated several key engineering points:
1. **Mass Centering:** Distributing the LiPo batteries radially around the upper shroud solves the typical high-CoG instability of single-ducted VTOLs.
2. **Torque Compensation:** Using three independent exhaust vanes at 120° allows full 3-axis control (pitch, roll, and counter-torque yaw) from a single EDF.
3. **Manufacturability:** Modular assembly separated into an upper intake duct, a central servo/battery collar, and lower control surfaces suitable for FDM/SLA 3D printing.

---

## 📂 Repository Contents

* `README.md` — Project documentation and feasibility overview.
* `/CAD` *(optional)* — 3D assembly files and renders (`vtol1.png`).

---

## 🎓 Context

Developed as part of an engineering project pitch at **Reutlingen University** (*Hochschule Reutlingen*).
