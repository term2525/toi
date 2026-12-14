# Slip No 6: Temperature Notification using DHT11 Sensor

## Aim
To design, simulate, and analyze a real-time ambient temperature notification system using a DHT11 sensor, buzzer alert, and indicator LED with Arduino Uno in Proteus.

## Files in this Directory
- `practical_6_dht11_temperature.ino`: Arduino C++ source code with Adafruit DHT sensor library (imported from `IOT/Slips/Slip_6_Temperature_Notification_DHT11`)
- `circuit_diagram.png`: Proteus circuit schematic of Arduino Uno, DHT11 sensor, Buzzer, LED, and Virtual Terminal

## Hardware & Pin Connections
- Arduino Digital Pin 2 -> DHT11 Data Pin (Pull-up configured)
- Arduino Digital Pin 8 -> Audio Alert Buzzer (+)
- Arduino Digital Pin 13 -> High/Low Alert LED (Anode via 330 ohm resistor)
- Virtual Terminal: Arduino TX (Pin 1) -> Terminal RXD
- Baud Rate: 9600 bps
