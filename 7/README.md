# Slip No 7: LDR to Vary Light Intensity of LED using Arduino

## Aim
To design, simulate, and analyze an ambient light sensing system using a Light Dependent Resistor (LDR) to dynamically regulate the brightness (light intensity) of an LED using PWM with Arduino Uno in Proteus.

## Files in this Directory
- `practical_7_ldr_light_intensity.ino`: Arduino C++ source code with PWM intensity mapping `analogWrite(9, ledBrightness)` (imported from `IOT/Slips/Slip_7_LDR_Light_Intensity`)
- `circuit_diagram.png`: Proteus circuit schematic of Arduino Uno, Torch LDR voltage divider, and LEDs

## Hardware & Pin Connections
- Arduino Analog Pin A0 -> LDR Voltage Divider Junction (LDR to +5V, 10k ohm resistor to GND)
- Arduino Digital Pin 9 (PWM) -> LED Anode for brightness regulation
- Arduino Digital Pin 13 -> Digital Alert LED Indicator
- Virtual Terminal: Arduino TX (Pin 1) -> Terminal RXD
- Baud Rate: 9600 bps
