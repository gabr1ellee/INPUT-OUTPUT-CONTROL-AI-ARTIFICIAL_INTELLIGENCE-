# INPUT-OUTPUT-CONTROL-AI-ARTIFICIAL_INTELLIGENCE-
This is a simulation of a flapping wing mechanism suitable for ornithopter robots and any avian practice.

Input and Output Control - Intelligent AI

Name: OGIDI AMEH GABRIEL
Matric No: U20MTE1067
GitHub Repository:[GitHub Repository Link](https://github.com)


1. Introduction

Intelligent robotic systems rely on coordinated input and output (I/O) control to translate human commands into smooth mechanical movement. Bio-inspired mechanisms, such as flapping-wing robots (ornithopters), require real-time adjustments to both stroke frequency and directional angle. In this project, a microcontroller processes analog inputs from a potentiometer and a dual-axis joystick to dynamically control the flapping speed and angular range of two synchronized servo motors.

2. Software / Application Used

• Simulation Platform: Wokwi Online Electronics Simulator
• Microcontroller: Arduino Uno R3
• Programming Language: C++ (using the standard Servo.h library)

3. Procedure (Drag-and-Drop Design Process)

1. Project Initialization: Opened Wokwi in a web browser and started a new Arduino Uno simulation workspace.
2. Component Selection: Used the drag-and-drop component menu (+) to place two micro servo motors, one rotary potentiometer, and one dual-axis analog joystick onto the canvas.
3. Power & Ground Wiring: Connected the VCC (5V) and GND pins of both servos, the potentiometer, and the joystick to the Arduino's 5V and GND power pins.
4. Input & Output Signal Connections:
	• Wired the potentiometer signal pin to analog input A0 to regulate flapping frequency.
	• Wired the joystick's vertical (VERT) and horizontal (HORZ) axes to analog inputs A1 and A2 to shift the directional range of the flap.
	• Connected the PWM control wires of Servo 1 and Servo 2 to digital PWM pins 9 and 10.
5. Code Implementation & Testing: Wrote a C++ program using a sine-wave algorithm to generate smooth, mirrored flapping strokes. Tested the simulation by adjusting the potentiometer to vary flapping speed and moving the joystick to dynamically shift the flapping angle range.

## 4. Circuit Screenshots & Simulation Recording

![Wokwi Circuit 1](wokwi.png)

![Wokwi Circuit 2](wokwi%20screenshot.png)

https://github.com
