# Multi-Zone Wearable Heating System

A battery-powered wearable heating system with six independently switched heating zones. Each zone uses a carbon fiber heating panel switched by a MOSFET. An ESP32 is used as a test controller. **Status: in progress.**

![Breadboard prototype](images/prototype.jpg)
*Single-zone breadboard prototype: ESP32, MOSFET switch, and thermistor.*

## Goal
Provide adjustable heating across six zones of a wearable garment, running about 5 hours on a small lithium battery.

## Design
- **Heaters:** carbon fiber panels, 5 W per zone (30 W / 6 A peak with all six on, at 5 V)
- **Switching:** each zone is switched by an N-channel MOSFET, driven from an ESP32 GPIO with a 10 kΩ pull-down on the gate
- **Sensing:** thermistor in a voltage divider with a 10 kΩ resistor, read through an ESP32 ADC pin
- **Safety:** a thermal switch in series with each heater panel
- **Power:** ~35 Wh battery (~9.5 Ah at 3.7 V), sized for 5 hours at 3 zones, accounting for duty cycle and boost-converter efficiency

![Single-zone schematic](images/Handdrawnschematic.png)
*Schematic of one heating zone. D5 drives the MOSFET gate, and D34 reads the thermistor.*

## Battery Sizing
[Add your calculation: 3 zones × 5 W = 15 W, over 5 hours = 75 Wh at full duty. Then show your duty-cycle and boost-converter-efficiency assumptions that bring it to ~35 Wh.]

## Current Status
- [x] Battery sizing
- [x] Breadboard prototype: one zone with ESP32, MOSFET, and thermistor
- [ ] Fix MOSFET switching from a 3.3 V gate signal (in progress)
- [ ] Control firmware: temperature sensing and PWM control
- [ ] Scale to six zones

## Debugging Log: MOSFET Switching Fault
**Symptom:** the heater panel does not heat when the MOSFET gate is driven from the ESP32's 3.3 V output, on two different MOSFETs.

| Test | Result |
|---|---|
| Heater wired directly to 5 V | Heats |
| Heater connected through a drain-source bridge (MOSFET bypassed) | Heats |
| Gate driven at 3.3 V from the ESP32, MOSFET #1 | Does not heat |
| Gate driven at 3.3 V from the ESP32, MOSFET #2 | Does not heat |

**What this shows:** the heater, the wiring, and the 5 V supply work. The problem only appears when the MOSFET is switched by the 3.3 V gate signal.

**Hypothesis:** both MOSFETs have a gate threshold that is too high for 3.3 V, so they are not fully turned on. [Add the part numbers and their datasheet V_GS(th) / R_DS(on) at 3.3 V if you have them.]

**Next steps:**
1. Measure gate voltage and drain-source voltage while the ESP32 drives the gate
2. Check the datasheet R_DS(on) at V_GS = 3.3 V for the parts I used
3. Replace the MOSFET with a logic-level part rated for 3.3 V gate drive

## Files
- prototype.jpg and HanddrawnSchematic: prototype photo and schematic

## License / Notes
Personal project. Work in progress.
