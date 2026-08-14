
# Davide G.P. Tamagni — Robotics & Mechatronics Build Portfolio
> **A curated showcase of physical electro-mechanical architecture, custom actuation, and automated instrumentation bridging the gap with autonomous software stacks.**

---

## 1. Actuation Systems & Custom Mechanisms

### Custom 48:1 Cycloidal Gear Reducer
* **Engineering Focus:** High-torque density and low-backlash robotic joints.
* **Execution Details:** Researched and fabricated a compact 48:1 ratio cycloidal drive utilizing 3D-printed internal profiles, eccentric bearings, and steel roller pins. Powered by a high performance DC motor with Hall encoder via a BTS7960 high current H-bridge motor driver. Configured, calibrated, and tuned PID position/velocity loops natively via Python scripting.

<img width="1439" height="503" alt="48:1 Cycloidal Drive" src="https://github.com/user-attachments/assets/2e062eb8-8ae8-4a90-acb9-339ebbcd0be7" />




### BLDC Motor Integrated Harmonic Gear Reducer
* **Engineering Focus:** Integrated compact powertrain modules and low-level actuation.
* **Execution Details:** Designed and built a custom mounting plate for a modular harmonic gear reducer nested directly onto a high-performance BLDC motor. Handled the mechanical alignment, tolerances, and structural constraints required to link low-backlash gearing with high-speed brushless motor outputs. The 3-phase BLDC motor is driven by an ODrive v3.6 Field-Oriented Control (FOC) board.

<img width="1272" height="417" alt="image" src="https://github.com/user-attachments/assets/6b61567d-5aa0-436d-a108-c225dcb26ce6" />




### Human-Inspired Hydraulic Ankle & Foot Assembly
* **Engineering Focus:** Bio-inspired kinematics for humanoid legged locomotion.
* **Execution Details:** Engineered a robotic ankle joint actuated by self-built hydraulic artificial muscles. System pressure was regulated via a high-pressure water pump driven by a custom 3-way servo valve manifold. Low-level micro-positioning and timing sequences were deployed natively via Arduino microcontroller architectures.

<img width="2838" height="1328" alt="image" src="https://github.com/user-attachments/assets/9bc523c6-e8ba-4d9e-9fe2-c63585c543c9" />


---

## 2. Instrumentation, Sensing & Automated Test Rigs

### Portable Digital Newton Force Meter
* **Engineering Focus:** Real-world sensor calibration, signal processing, and decoupling of manual diagnostic lag.
* **Execution Details:** Developed an autonomous, battery-operated diagnostic instrument based around an Arduino Nano to measure precise flowcell clamping inside medical DNA sequencing hardware. Wrote the embedded firmware to read the load cell output via an instrumentation amplifier, map non-linearities, and convert values natively to output real-time forces in Newtons onto an integrated LCD screen.
* **Calibration Methodology:** Calibrated the embedded firmware conversion curves by capturing simultaneous step-interval forces against a certified, high-accuracy commercial reference load cell rig, plotting regression curves to eliminate hysteresis, drift, and analog front-end sampling noise.

<img width="1490" height="1134" alt="image" src="https://github.com/user-attachments/assets/eabc40dc-f039-443c-8769-443575a72bcf" />



### Digital PC Fan Diagnostics & Calibration Tester
* **Engineering Focus:** Mixed-signal PCB layout, hardware debugging, and digital sensor validation.
* **Execution Details:** Designed, routed, and populated a custom diagnostic testing PCB in DipTrace to automate the profiling of high-performance cooling fans. Programmed embedded microcontrollers to read pulse-width modulation (PWM) control lines and read out real-time digital tachometer sensor feedback, mapping performance curves against engineering thresholds.

<img width="2758" height="1204" alt="image" src="https://github.com/user-attachments/assets/e614596b-8afe-45ce-bcce-134011ad09f3" />



### High-Current Power Board Test Rig and Power Soak Distribution System
* **Engineering Focus:** Ruggedized Hardware-in-the-Loop (HIL) safety validation and environmental stress testing.
* **Execution Details:** Designed and deployed a test rig for high current power boards, and a cost-effective, multi-module 200A 24V soak testing system powered by a Meanwell PSU via insulated internal aluminium bus bars for Ministry of Defence (MoD) server validation. Machined galvanised steel conduits utilizing an in-house CNC mill to house dual LED voltage/current telemetry loops, discrete fusing, and robust electrical harness distribution lines.

<img width="1396" height="514" alt="image" src="https://github.com/user-attachments/assets/d54303e6-2162-49f2-81f7-05ea37d615bc" />



### SMA-Actuated Microfluidic Manifold System
* **Engineering Focus:** Micro-precision fluidics, Memory Metal actuation, and real-time closed-loop telemetry.
* **Execution Details:** Engineered a high-precision microfluidic manifold actuated by 3 Memetis Shape Memory Alloy (SMA) miniature valves driven via a custom-tuned current driver module. Integrated the system directly with a DNA sequencing laboratory test rig's control electronics. 
* **Software Interfacing:** Wrote background Python scripts within an Ubuntu Linux environment to orchestrate valve triggering cycles while simultaneously reading, processing, and plotting active pressure and flow rate sensor telemetry streams on-screen in real time.

<img width="1434" height="614" alt="image" src="https://github.com/user-attachments/assets/15f09cb2-7411-4e6f-a428-73dbd2f75c42" />



### Thermal & Pneumatic PCR Subassembly Interface
* **Engineering Focus:** Thermo-electric (TEC/PELTIER) regulation, pneumatic manifold control, and cartridge interfacing.
* **Execution Details:** Designed and built improvements on a multi-discipline mechatronic subassembly featuring an actuated pneumatic manifold and integrated Thermoelectric Modules (TEM) to interface directly with a microfluidic cartridge fin structure during the Polymerase Chain Reaction (PCR) stage. 
* **Systems Integration:** Managed the tight spatial tolerances, sealing vectors, and dynamic heat-sinking profiles necessary to maintain rapid, deterministic thermal cycling and pressure driving line distribution during active diagnostic sequencing and analysis routines.

<img width="1392" height="712" alt="image" src="https://github.com/user-attachments/assets/00ead1e5-1cfe-487a-b478-60483aece3e7" />


---

## 3. Automated Manipulation & Mobile Robotics

### Automated 4-DOF R&D Pipettor Robot
* **Engineering Focus:** Cylindrical coordinate kinematics, positional feedback, and subsystem integration.
* **Execution Details:** Built a 4-DOF liquid-dispensing manipulator utilizing a rotating base for angular side-to-side sweeping combined with linear Z (vertical up/down) and Y (radial front/rear) translation axes. Driven by 3 NEMA 14 stepper motors equipped with incremental encoders, and an auxiliary micro-DC motor for automated pipette ejection tracking.
* **Systems Integration:** Designed, routed, and prototyped a custom relay driver PCB, integrating it directly into the hardware controller to drive the automated pipettor head mechanics and coordinate multi-axis motion profiling asynchronously via background Python scripts tied to a Linux Qt workstation GUI.

<img width="1376" height="914" alt="image" src="https://github.com/user-attachments/assets/8d000632-f1fc-45f8-9bf2-c7f1f358d7a5" />



### "Egg Picker" Automated Sorting Robot
* **Engineering Focus:** Fragile payload handling, end-effector compliance, and contact force management.
* **Execution Details:** Developed and deployed a 2-DOF Z axis end link for a sorting manipulator tasked with identifying, picking, and placing highly fragile organic objects (eggs). Engineered a custom compliant end-effector mechanism to distribute clamping pressure evenly, eliminating surface stress fractures while ensuring secure dynamic translation.

<img width="1380" height="1186" alt="image" src="https://github.com/user-attachments/assets/add4cbfa-9f7d-4691-afe4-609e83f61d3b" />



### Mobile Robotics & SLAM Workspace
* **Engineering Focus:** LiDAR/RGB-D spatial coordinate transformations and hardware mapping loops.
* **Execution Details:** Configured a differential-drive TurtleBot mobile platform equipped with an RGB-D camera sensor array. Deployed native SLAM nodes under Ubuntu Linux to map real-time 3D spatial environments, processing environment point clouds for reactive obstacle navigation.

<img width="3090" height="757" alt="image" src="https://github.com/user-attachments/assets/12649646-d025-41b8-9b49-b1f4c5c6d374" />

