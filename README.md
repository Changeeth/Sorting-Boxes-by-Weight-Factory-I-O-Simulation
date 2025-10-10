# 🏭 Smart Box Sorting System Using Siemens TIA Portal & Factory I/O

This project demonstrates an **automated box sorting system** developed using **Siemens TIA Portal V20**, **S7-PLCSIM V20**, and **Factory I/O**.  
The system sorts boxes based on their **weight** into three different conveyors — left, middle, and right — simulating an **intelligent industrial automation setup**.

---

## 🚀 Project Overview

In this virtual factory setup, boxes of different weights are automatically sorted on a main conveyor using a weight scale.  
Each box is directed to a specific conveyor (Left, Middle, or Right) based on its measured weight.

| Box Type | Weight | Sorting Direction |
|-----------|---------|------------------|
| Light Box | 8 kg | Left Conveyor |
| Medium Box | 10 kg | Middle Conveyor |
| Heavy Box | 15 kg | Right Conveyor |

---

## ⚙️ Tools and Technologies Used

- **PLC Programming:** Siemens **TIA Portal V20**
- **Simulation Environment:** **S7-PLCSIM V20**
- **Factory Simulation:** **Factory I/O**
- **PLC Model:** Siemens **S7-1200 (Virtual PLC)**
- **Programming Language:** Ladder Logic (LAD)

---

## 🧩 System Description

### 1. **System Components**
- **Start Push Button:** Initiates the complete sorting process.
- **Main Conveyor:** Transports boxes towards the weight scale.
- **Weight Scale:** Measures box weight (0–10 V analog signal).
- **Diffusion Sensor (Entry):** Detects box presence before the scale.
- **Diffusion Sensors (Exit):** Detect box exits and reset sorter tags.
- **Pop-Up Wheel Sorter:** Diverts boxes to appropriate conveyors.
- **Reset Push Button:** Stops the system and resets all active bits.
- **Digital Displays:**
  - Display 1 → 8 kg box count  
  - Display 2 → 10 kg box count  
  - Display 3 → 15 kg box count  
  - Display 4 → Current measured weight  

> 💡 Note: Box counters are **not reset** when the Reset PB is pressed — enabling total box tracking across runs.

---

## 🔄 Working Principle

1. Press the **Start PB** → All conveyors (Main, Left, Middle, Right) start.  
2. Boxes emitted by the emitter move along the main conveyor.  
3. When a box reaches the **diffusion sensor**, the weight scale conveyor starts.  
4. Once the box is centered on the scale, the conveyor halts momentarily, weight is measured, and logic decides the sorting path:
   - **8 kg:** Left Conveyor → `Send Left` and `Send Forward` = TRUE  
   - **10 kg:** Middle Conveyor → `Send Forward` = TRUE  
   - **15 kg:** Right Conveyor → `Send Right` and `Send Forward` = TRUE  
5. After sorting, **exit sensors** detect the box and reset sorting tags.
6. The **Reset PB** can stop the process anytime, setting all bits to zero (excluding counters).

---

## 🧠 Control Logic (Summary)

- **Weight → Voltage Range (0–10 V):**
  - 8 kg ≈ Low range  
  - 10 kg ≈ Medium range  
  - 15 kg ≈ High range
- **Pop-Up Sorter Activation:**
  - Triggered via digital outputs based on the weight range.
- **Counters:**
  - Incremented based on the conveyor the box exits from.

---

## 🖥️ Project Snapshots

### 🧱 Siemens TIA Portal View
<p align="center">
  <img src="images/img01.png" width="45%" />
  <img src="images/img02.png" width="45%" />
</p>
<p align="center">
  <img src="images/img03.png" width="45%" />
</p>

### 🧩 Factory IO Simulation Environment
<p align="center">
  <img src="images/img04.png" width="45%" />
  <img src="images/img05.png" width="45%" />
</p>
<p align="center">
  <img src="images/img06.png" width="45%" />
</p>

---

## 🎥 Demonstration Video

Watch the full system demonstration on YouTube 👇  

[![YouTube Demo](https://img.shields.io/badge/🎬%20Watch%20Project%20Demo-red?style=for-the-badge)](https://youtu.be/Dy4Iioz8vZ8)

---

## 🧾 Author

**Changeethan Sujinthan**  
Undergraduate – Electrical Engineering  
University of Moratuwa  
🔗 [LinkedIn](https://www.linkedin.com/in/changeethan-sujinthan-7069a7327/)  

---
