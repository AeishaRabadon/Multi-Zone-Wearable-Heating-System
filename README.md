# Multi-Zone Wearable Heating System

A battery-powered wearable heating system with six independently switched heating zones, controlled by an ESP32. **Status: in progress.**

![Prototype](images/prototype.jpg)
*Single-zone breadboard prototype: ESP32, MOSFET switch, thermistor sensing.*

## Goal
Provide adjustable heating in six zones of a wearable garment, running for 5 hours on a small lithium battery.

## Design
- **Heaters:** carbon fiber panels, 5 W per zone (30 W / 6 A peak with all six on, at 5 V)
- **Switching:** each zone switched by a MOSFET driven from an ESP32 GPIO
- **Sensing:** thermistor with a 10 kΩ divider read through the ESP32's ADC
- **Safety:** thermal switch in series with the heater panel
- **Power:** ~35 Wh battery (~9.5 Ah at 3.7 V), sized for 5 hours at 3 zones, accounting for duty cycle and boost-converter efficiency

![Hand-drawn schematic](images/schematic.jpg)
*Prototype schematic for one zone. D5 drives the MOSFET gate (10 kΩ pull-down), D34 reads the thermistor.*

## Battery sizing
[Show your calculation here: 3 zones × 5 W = 15 W, × 5 h = 75 Wh at full duty, adjusted for the duty cycle and boost-converter efficiency to ~35 Wh. Write out your real assumptions for duty cycle and efficiency.]

## Current Status
- [x] Battery sizing
- [x] Breadboard prototype: single zone with ESP32, MOSFET, and thermistor
- [ ] Fix MOSFET switching from a 3.3 V gate signal (in progress)
- [ ] Control firmware (temperature sensing and PWM control)
- [ ] Scale to six zones

## Debugging Log: MOSFET switching fault
**Symptom:** the heater panel heats when wired directly to 5 V or through a drain-source bridge, but not when the gate is driven at 3.3 V from the ESP32, on two different MOSFETs.

**Suspected cause:** the MOSFETs are not logic-level, so a 3.3 V gate signal doesn't fully turn them on.

**Next step:** try a logic-level MOSFET (low gate threshold voltage) and measure gate voltage and drain current to confirm.

## Files
- `images/`: prototype photo and schematic
- [`firmware/`: ESP32 code, if you have it]
- [`simulation/`: LTspice file, if you have it]
