# Ultrasonic Distance Sensor

This project is an embedded C application for a Renesas RA microcontroller board. It uses an ultrasonic sensor's trigger and echo signals to estimate distance, then changes the board LED's blink rate according to the measured distance.

## Hardware Pin Assignments

| Function | RA board pin |
|---|---|
| Trigger (TRIG) | P100 |
| Echo (ECHO) | P101 |
| LED3 | P003 |

These assignments are defined at the top of `ultrasonic-distance-sensor.c`.

## How It Works

1. Sends a 10-microsecond trigger pulse to the ultrasonic sensor.
2. Waits for the echo input to go HIGH and measures the echo pulse duration in software.
3. Estimates the distance from the measured pulse duration.
4. Changes the LED3 blink interval based on the calculated distance.

## LED Behaviour

| Calculated distance | LED blink interval |
|---|---|
| Less than 10 cm | 200 ms ON / 200 ms OFF |
| 10 cm to less than 20 cm | 500 ms ON / 500 ms OFF |
| 20 cm or more | 1 second ON / 1 second OFF |

## Development Environment

- Platform: Renesas RA microcontroller
- Framework: Renesas Flexible Software Package (FSP)
- Source file: `ultrasonic-distance-sensor.c`
- Header dependency: `hal_data.h`

## Setup Notes

- Use a Renesas RA project configured for the target board and FSP version.
- Configure P100 and P101 for the sensor trigger and echo signals, and P003 for LED3, using the project's I/O configuration.
- Ensure the sensor's electrical levels are compatible with the microcontroller GPIO pins. Use suitable level shifting where required.
- The source depends on generated `hal_data.h` and the project's configured I/O port and delay modules. These generated project files are not included here.

## Important

This is a coursework/demo implementation. The source uses software polling to detect the echo pulse. For a more robust application, add timeout handling so the program cannot wait indefinitely if an echo is not received, and verify the distance conversion against the sensor and timing configuration used by the hardware.
