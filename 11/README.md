# Slip No 11: Raspberry Pi GPIO Control using Python

## Aim
To write, execute, and analyze an interactive Python program on Raspberry Pi to perform hardware GPIO interfacing:
a) Light an LED through a Python program
b) Get input from two switches and switch on corresponding LEDs
c) Flash an LED at a given ON time and OFF time cycle, where the two times are taken from a file (`times.txt`)

## Files in this Directory
- `practical_11_raspberry_pi_gpio.py`: Python script with interactive CLI menu and RPi.GPIO control
- `times.txt`: Text file specifying LED ON duration and OFF duration in seconds

## Hardware & Pin Connections (BCM Numbering)
- `LED_PIN` (GPIO 18 / Physical Pin 12): Single LED indicator for Program A
- `SW1_PIN` (GPIO 17 / Physical Pin 11): Push button switch 1 (Internal pull-down)
- `SW2_PIN` (GPIO 27 / Physical Pin 13): Push button switch 2 (Internal pull-down)
- `LED1_PIN` (GPIO 22 / Physical Pin 15): Output LED driven by Switch 1
- `LED2_PIN` (GPIO 23 / Physical Pin 16): Output LED driven by Switch 2
- `FLASH_LED_PIN` (GPIO 24 / Physical Pin 18): Flashing LED driven by file parameters

## Execution Environment
- Raspberry Pi 4 Model B (Broadcom BCM2711, 40-pin GPIO Header)
- Operating System: Raspberry Pi OS
- Python 3.x with `RPi.GPIO` library
