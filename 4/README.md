# Slip No 4: Sensing a Finger Placed on Board (Touch Sensor)

## Aim
To design, simulate, and analyze an Arduino-based finger touch detection system using a Capacitive Touch Sensor (TTP223 / LogicState simulator) in Proteus.

## Files in this Directory
- `practical_4_finger_touch_sensor.ino`: Arduino C++ source code (imported from `IOT/Slips/Slip_4_Finger_Touch_Sensor`)
- `circuit_diagram.png`: Proteus circuit schematic of Arduino Uno, Touch Sensor input, LED, and Virtual Terminal

## Hardware & Pin Connections
- Arduino Digital Pin 2 -> Capacitive Touch Sensor Output (LOGICSTATE / Switch)
- Arduino Digital Pin 13 -> Indicator LED (Anode via 330 ohm resistor to GND)
- Virtual Terminal: Arduino TX (Pin 1) -> Terminal RXD
- Baud Rate: 9600 bps
