# INPUT-OUTPUT-CONTROL-AI-ARTIFICIAL_INTELLIGENCE-

A simulation of a flapping wing mechanism for ornithopters and avian robotics, featuring input/output control by **OGIDI AMEH GABRIEL (U20MTE1067)**.  
* **GitHub Repository:** [GitHub Repository Link](https://github.com)

## 1. Introduction
Bio-inspired ornithopter robots use coordinated I/O control to translate commands into mechanical movement, adjusting stroke frequency and directional angles in real time via a microcontroller.

## 2. Software & Components
* **Simulation Platform:** Wokwi Online Electronics Simulator  
* **Microcontroller:** Arduino Uno R3 (C++ / `Servo.h` library)  
* **Hardware:** 2x Micro Servo Motors, Rotary Potentiometer, Dual-Axis Analog Joystick  

## 3. Procedure
1. **Initialization:** Set up a new Arduino Uno workspace in Wokwi.
2. **Wiring:** Connected power/GND rails and hooked up the potentiometer to `A5`, joystick axes to `A1`/`A2`, and servo PWM wires to digital pins `9` and `10`.
3. **Execution:** Implemented a C++ routine to drive synchronized, smooth flapping strokes governed by user inputs.

## 4. Circuit Screenshots & Simulation Recording
![Wokwi Circuit 1](wokwi.png)

![Wokwi Circuit 2](wokwi%20screenshot.png)

https://github.com
