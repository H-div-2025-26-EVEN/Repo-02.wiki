# Automated Braiding Machine Engineering Report

This repository contains the engineering documentation, system architecture matrices, and functional verification charts for the automated braiding machine project.

---

## 1. PUGH CHART (Concept Selection Matrix)

The system criteria were evaluated against a baseline configuration (Datum) to select the optimal design architecture.

| Selection Criteria | Datum (Concept 1) | Concept 2 (Gear Drive) | Concept 3 (Track/Bobbin) | Concept 4 (Hybrid System) |
| :--- | :---: | :---: | :---: | :---: |
| **Manufacturing Cost** | 0 | -1 | -1 | -1 |
| **Ease of Maintenance** | 0 | +1 | 0 | +1 |
| **Design Complexity** | 0 | -1 | -1 | -1 |
| **Reliability / Durability**| 0 | +1 | +1 | +2 |
| **Precision & Control** | 0 | +2 | +1 | +2 |
| **Material Versatility** | 0 | 0 | +1 | +1 |
| **Stitch Density Stability**| 0 | +2 | +1 | +1 |
| **Total +** | 0 | 6 | 4 | 7 |
| **Total -** | 0 | 2 | 2 | 3 |
| **Total 0** | 7 | 1 | 3 | 0 |
| **Net Score** | **0** | **+4** | **+2** | **+4** |
| **Rank** | **2** | **1** | **3** | **1** |
| **Continue?** | No | **YES (Selected)** | No | No |

---

## 2. JUSTIFICATION & DESIGN MATRIX

The following table justifies the qualitative rankings given to each concept choice throughout the selection cycle.

| Concept ID | Advantages | Disadvantages | Technical Justification |
| :--- | :--- | :--- | :--- |
| **Concept 1 (Datum)** | Low initial cost; simple structure. | Poor tension regularity; low structural stability over long runtimes. | Serves as a baseline but fails to meet precision benchmarks required for tight-tolerance braiding. |
| **Concept 2 (Gear Drive)** | **High torsional rigidity; exceptionally precise gear indexing; highly predictable mechanical timing.** | High acoustic profile; susceptible to binding if foreign debris enters the gear teeth mesh. | **By utilizing an interlocking direct gear-train mesh, mechanical play and slip are eliminated. This guarantees precise carrier handoffs along the horn paths, optimizing pattern execution.** |
| **Concept 3** | Smooth path routing; minimal friction wear on bobbins. | Difficult to calibrate track gaps; complex assembly stack-up. | High performance potential but manufacturing complexity limits manual prototyping constraints. |
| **Concept 4 (Hybrid)**| Dual-motor decoupled coordination; optimal tension feedback loops. | Higher bill of materials (BOM) cost; advanced firmware layout needed. | Offers strong firmware flexibility but increases electrical complexity beyond the project's current scope compared to a mechanical gear linkage. |

---

## 3. SELECTED DESIGN SPECIFICATION

The system is built upon **Concept 2: The Gear Drive Architecture System Scheme**, driven by an ESP32 microprocessor unit:

* **Primary Drive Actuation & Indexing:** A centralized high-torque NEMA step motor driving an interlocking spur/sun gear cluster. This gear layout delivers positive mechanical handoffs to the orbital carrier horns without relying on friction-based movement.
* **Synchronized Take-Up System:** Driven via a direct mechanical take-off or highly synchronized sub-routines to match line advance directly to the gear rotations, keeping the mechanical timing locked.
* **Structural Framing:** Rigid structural enclosure plates precisely CNC-milled or 3D-printed to maintain absolute center-to-center distances between interlocking gears, preventing backlash.

---

## 4. FUNCTION CLUSTERING




<img width="1024" height="559" alt="image" src="https://github.com/user-attachments/assets/2ab986bf-c7c0-4949-9ff3-36c06bdb113d" />






## 5. SUBSYSTEM ARCHITECTURE SPECIFICATIONS

### 5.5 Subsystem List

| SL. No. | Subsystem |
| :---: | :--- |
| 1 | Power & Control |
| 2 | Rotational Mechanics |
| 3 | Linear Take-Up & Tensioning |
| 4 | Material Path & Formation |

### 5.6 Interaction Between Subsystems

#### 5.6.1 Subsystem Cross-Interaction Matrix (Inputs)

| Material and Data Input System | With Power & Control | With Rotational Mechanics | With Linear Take-Up | With Material Path & Formation |
| :--- | :---: | :---: | :---: | :---: |
| **Spatial** | | | | |
| **Data** | ✅ | ✅ | ✅ | |
| **Material** | | ✅ | ✅ | ✅ |

#### 5.6.2 Material Path & Formation Subsystem Interfaces

| Material Path & Formation System | Power & Control | Rotational Mechanics | Linear Take-Up |
| :--- | :---: | :---: | :---: |
| **Spatial** | | | |
| **Data** | ✅ | ✅ | ✅ |
| **Material** | | ✅ | ✅ |

---