# Slip No 2: Distance Measurement using Ultrasonic Sensor & LED Blink

## Aim
To design, simulate, and analyze a distance measurement system using an HC-SR04 ultrasonic sensor and control the blinking frequency of an indicator LED based on proximity using Arduino Uno in Proteus.

## Files in this Directory
- `practical_2_ultrasonic_distance_led.ino`: Arduino C++ source code with adaptive LED blinking based on distance (imported from `IOT/Slips/Slip_2_Distance_Measurement_LED`)
- `circuit_diagram.png`: Proteus circuit schematic of Arduino Uno, HC-SR04, Potentiometer, and LED

## Hardware & Pin Connections
- Arduino Digital Pin 9 -> HC-SR04 Trig Pin (Output Pulse)
- Arduino Digital Pin 8 -> HC-SR04 Echo Pin (Input Pulse)
- Arduino Digital Pin 13 -> Indicator LED (Anode via 330 ohm resistor to GND)
- HC-SR04 Test Pin -> Potentiometer (POT-HG) Wiper
- Virtual Terminal: Arduino TX (Pin 1) -> Terminal RXD
- Baud Rate: 9600 bps
