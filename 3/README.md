# Slip No 3: Detecting Vibration of an Object with Sensor

## Aim
To design, simulate, and analyze an object vibration detection system using a vibration sensor (SW-420 / LogicState simulator) and Arduino Uno in Proteus.

## Files in this Directory
- `practical_3_vibration_sensor.ino`: Arduino C++ source code (imported from `IOT/Slips/Slip_3_Vibration_Sensor`)
- `circuit_diagram.png`: Proteus circuit schematic of Arduino Uno, LogicState simulator, LED, and Virtual Terminal

## Hardware & Pin Connections
- Arduino Digital Pin 2 -> Vibration Sensor Output (LOGICSTATE / Switch)
- Arduino Digital Pin 13 -> Indicator LED (Anode via 330 ohm resistor to GND)
- Virtual Terminal: Arduino TX (Pin 1) -> Terminal RXD
- Baud Rate: 9600 bps
