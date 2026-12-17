# PIC18F4520 Microcontroller Projects

This folder contains three embedded C programs developed for the **PIC18F4520 microcontroller** using MPLAB X IDE and the XC8 compiler.

## Projects

### 1. LCD Message and LED Timer
**File:** `lcd-led-timer.c`

- Displays `Beautiful Day!`, `Microcontroller!`, and `Love it!` on a 16x2 LCD.
- Uses Timer0 to update the LCD message at approximately 3-second intervals.
- Turns LEDs connected to PORTD on and off at 3-second intervals.

**Dependencies:** This source includes `config.h` and `lcd.h`. Add the matching support files and LCD library to your MPLAB X project before building.

### 2. Four-Digit Seven-Segment Display
**File:** `four-digit-seven-segment.c`

- Drives four multiplexed common-cathode seven-segment displays.
- Shows `0253` at startup, followed by `4027` and `7755`.
- Generates pseudo-random digits after the three specified display sets.
- Uses Timer0 to request a new number approximately every 2 seconds.
- Uses PORTD for segment data and RA2 to RA5 to select the displays.

### 3. Dual Seven-Segment Counter
**File:** `dual-seven-segment-counter.c`

- Drives a common-anode display through PORTD and a common-cathode display through PORTC.
- PORTD counts upward from 0 to 9.
- PORTC counts downward from 9 to 0.
- Both displays update approximately every 2 seconds using Timer0.

## Development Environment

- Microcontroller: PIC18F4520
- IDE: MPLAB X IDE
- Compiler: Microchip XC8
- Timer: Timer0

## Notes

- Check the segment wiring and bit order against your circuit before running the programs.
- Timer intervals depend on the oscillator configuration and hardware.
- The LCD program requires `config.h` and `lcd.h`, which are not included in this folder.
