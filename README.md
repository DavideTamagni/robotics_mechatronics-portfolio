
# Davide G.P. Tamagni — Robotics & Mechatronics Build Portfolio
> **A curated showcase of physical electro-mechanical architecture, custom actuation, and automated instrumentation bridging the gap with autonomous software stacks.**

---

## 🛠️ 1. Actuation Systems & Custom Mechanisms

### Custom 48:1 Cycloidal Gear Reducer
* **Engineering Focus:** High-torque density and low-backlash robotic joints.
* **Execution Details:** Researched and fabricated a compact 48:1 ratio cycloidal drive utilizing 3D-printed internal profiles, eccentric bearings, and steel roller pins. Wired to a BTS7960 high current H-bridge motor driver. Configured, calibrated, and tuned PID position/velocity loops natively via Python scripting.

<img width="1439" height="503" alt="48:1 Cycloidal Drive" src="https://github.com/user-attachments/assets/2e062eb8-8ae8-4a90-acb9-339ebbcd0be7" />



### BLDC Motor Integrated Planetary Gear Reducer
* **Engineering Focus:** Integrated compact powertrain modules and low-level actuation.
* **Execution Details:** Designed and built a custom mounting plate for a modular planetary gear reducer nested directly onto a high-performance BLDC motor. Handled the mechanical alignment, tolerances, and structural constraints required to link low-backlash gearing with high-speed brushless motor outputs.

[DRAG & DROP BLDC GEAR REDUCER IMAGE/VIDEO HERE]


### Human-Inspired Hydraulic Ankle & Foot Assembly
* **Engineering Focus:** Bio-inspired kinematics for humanoid legged locomotion.
* **Execution Details:** Engineered a robotic ankle joint actuated by self-built hydraulic artificial muscles. System pressure was regulated via a high-pressure water pump driven by a custom 3-way servo valve manifold. Low-level micro-positioning and timing sequences were deployed natively via Arduino microcontroller architectures.

[DRAG & DROP ANKLE/FOOT IMAGE HERE]

---

## 📊 2. Instrumentation, Sensing & Automated Test Rigs

### Portable Digital Newton Force Meter
* **Engineering Focus:** Real-world sensor calibration, signal processing, and decoupling of manual diagnostic lag.
* **Execution Details:** Developed an autonomous, battery-operated diagnostic instrument based around an Arduino Nano to measure precise flowcell clamping inside medical DNA sequencing hardware. Wrote the embedded firmware to read the load cell output via an instrumentation amplifier, map non-linearities, and convert values natively to output real-time forces in Newtons onto an integrated LCD screen.
* **Calibration Methodology:** Calibrated the embedded firmware conversion curves by capturing simultaneous step-interval forces against a certified, high-accuracy commercial reference load cell rig, plotting regression curves to eliminate hysteresis, drift, and analog front-end sampling noise.

[DRAG & DROP NEWTON METER IMAGE HERE]


### Digital PC Fan Diagnostics & Calibration Tester
* **Engineering Focus:** Mixed-signal PCB layout, hardware debugging, and digital sensor validation.
* **Execution Details:** Designed, routed, and populated a custom diagnostic testing PCB in DipTrace to automate the profiling of high-performance cooling fans. Programmed embedded microcontrollers to read pulse-width modulation (PWM) control lines and read out real-time digital tachometer sensor feedback, mapping performance curves against engineering thresholds.

[DRAG & DROP FAN TESTER IMAGE HERE]


### High-Current Power Soak Distribution System
* **Engineering Focus:** Ruggedized Hardware-in-the-Loop (HIL) safety validation and environmental stress testing.
* **Execution Details:** Designed and deployed a cost-effective, multi-module 200A 24V soak testing system powered by a Meanwell PSU via insulated internal aluminium bus bars for Ministry of Defence (MoD) server validation. Machined galvanised steel conduits utilizing an in-house CNC mill to house dual LED voltage/current telemetry loops, discrete fusing, and robust electrical harness distribution lines.

[DRAG & DROP TEST RIG IMAGE HERE]


### SMA-Actuated Microfluidic Manifold System
* **Engineering Focus:** Micro-precision fluidics, Memory Metal actuation, and real-time closed-loop telemetry.
* **Execution Details:** Engineered a high-precision microfluidic manifold actuated by 3 Memetis Shape Memory Alloy (SMA) miniature valves driven via a custom-tuned current driver module. Integrated the system directly with a DNA sequencing laboratory test rig's control electronics. 
* **Software Interfacing:** Wrote background Python scripts within an Ubuntu Linux environment to orchestrate valve triggering cycles while simultaneously reading, processing, and plotting active pressure and flow rate sensor telemetry streams on-screen in real time.

[DRAG & DROP SMA MANIFOLD IMAGE/VIDEO HERE]


### Thermal & Pneumatic PCR Subassembly Interface
* **Engineering Focus:** Thermo-electric (TEC/PELTIER) regulation, pneumatic manifold control, and cartridge interfacing.
* **Execution Details:** Designed and built improvements on a multi-discipline mechatronic subassembly featuring an actuated pneumatic manifold and integrated Thermoelectric Modules (TEM) to interface directly with a microfluidic cartridge fin structure during the Polymerase Chain Reaction (PCR) stage. 
* **Systems Integration:** Managed the tight spatial tolerances, sealing vectors, and dynamic heat-sinking profiles necessary to maintain rapid, deterministic thermal cycling and pressure driving line distribution during active diagnostic sequencing and analysis routines.

[DRAG & DROP PCR SUBASSEMBLY IMAGE HERE]

---

## 🤖 3. Automated Manipulation & Mobile Robotics

### Automated 4-DOF R&D Pipettor Robot
* **Engineering Focus:** Cylindrical coordinate kinematics, positional feedback, and subsystem integration.
* **Execution Details:** Built a 4-DOF liquid-dispensing manipulator utilizing a rotating base for angular side-to-side sweeping combined with linear Z (vertical up/down) and Y (radial front/rear) translation axes. Driven by 3 NEMA 14 stepper motors equipped with incremental encoders, and an auxiliary micro-DC motor for automated pipette ejection tracking.
* **Systems Integration:** Designed, routed, and prototyped a custom relay driver PCB, integrating it directly into the hardware controller to drive the automated pipettor head mechanics and coordinate multi-axis motion profiling asynchronously via background Python scripts tied to a Linux Qt workstation GUI.

[DRAG & DROP PIPETTOR IMAGE HERE]


### "Egg Picker" Automated Sorting Robot
* **Engineering Focus:** Fragile payload handling, end-effector compliance, and contact force management.
* **Execution Details:** Developed and deployed a 2-DOF Z axis end link for a sorting manipulator tasked with identifying, picking, and placing highly fragile organic objects (eggs). Engineered a custom compliant end-effector mechanism to distribute clamping pressure evenly, eliminating surface stress fractures while ensuring secure dynamic translation.

[DRAG & DROP EGG PICKER IMAGE HERE]


### Mobile Robotics & SLAM Workspace
* **Engineering Focus:** LiDAR/RGB-D spatial coordinate transformations and hardware mapping loops.
* **Execution Details:** Configured a differential-drive TurtleBot mobile platform equipped with an RGB-D camera sensor array. Deployed native SLAM nodes under Ubuntu Linux to map real-time 3D spatial environments, processing environment point clouds for reactive obstacle navigation.

[DRAG & DROP TURTLEBOT IMAGE HERE]
