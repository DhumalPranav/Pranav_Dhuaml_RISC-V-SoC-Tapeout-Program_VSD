# 🧠 Fundamentals of SoC Design – VSDBabySoC

## 📍 Overview

This module explores the design of a compact, open-source System on Chip (SoC) using the **Sky130 process node**. The SoC integrates:

- 🧮 **RVMYTH RISC-V CPU core**
- ⏱️ **Phase-Locked Loop (PLL)** for clock synchronization
- 🔊 **10-bit Digital-to-Analog Converter (DAC)** for analog output

The goal is to demonstrate digital-analog interfacing and embedded system integration in a student-friendly, reproducible format.

---

## 🧩 What is an SoC?

A **System on Chip (SoC)** combines multiple components—CPU, memory, I/O, GPU, DSP, and power management—into a single silicon die.

### 🔧 Key Components

| Component | Role |
|----------|------|
| **CPU** | Executes instructions and controls operations |
| **Memory** | Stores temporary and permanent data |
| **I/O Ports** | Interfaces with peripherals |
| **GPU/DSP** | Handles graphics and signal processing |
| **Power Management** | Regulates energy consumption |

### ✅ Benefits

- Space-saving and portable
- Energy-efficient
- High performance
- Cost-effective
- Reliable

---

## 🛠 VSDBabySoC Design Flow

### 1. Initialization & Clock Generation
- PLL activates on input signal
- Generates stable clock for RVMYTH and DAC
- Ensures synchronized operation

### 2. Data Processing via RVMYTH
- Uses `r17` register to cycle digital values
- Prepares data for analog conversion

### 3. Analog Output via DAC
- Converts 10-bit digital values to analog signal
- Output saved in `OUT` file for external devices

---

## 🔍 Component Breakdown

### 🧠 RVMYTH (RISC-V CPU)
- Open-source, customizable processor
- Executes instructions and manages data flow

### ⏱️ Phase-Locked Loop (PLL)
- Synchronizes output phase with input signal
- Includes Phase Detector, Loop Filter, and VCO
- Handles jitter, delay, and frequency stability

### 🔊 Digital-to-Analog Converter (DAC)
- Converts binary input to analog voltage
- Uses R-2R Ladder architecture
- Enables multimedia interfacing

---

## 📚 SoC Types

| Type | Description | Use Cases |
|------|-------------|-----------|
| **Microcontroller-based** | Low power, simple control | IoT, appliances |
| **Microprocessor-based** | OS support, multitasking | Phones, tablets |
| **Application-Specific** | High-performance, task-specific | AI, graphics, networking |

---

## 🎓 Learning Outcomes

- Understand SoC integration and modular design
- Explore RISC-V architecture and register-level control
- Implement PLL for clock synchronization
- Apply DAC principles for analog output
- Gain hands-on experience with Sky130-based tapeouts

---

## 📁 Repository Structure

```bash
11. Fundamentals of SoC Design/
├── README.md
├── DAC/
├── PLL/
├── RVMYTH/
└── OUT/

