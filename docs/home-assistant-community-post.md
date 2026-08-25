# Home Assistant Community post draft

## ESPHome package for Easun SMS hybrid inverters (CVTE Modbus RTU)

I've been running a native ESPHome integration for my Easun SMS inverter
continuously for the last three weeks, and I'm ready to share the project for
testing and feedback.

It communicates locally over Modbus RTU through an ESP32 and appears in Home
Assistant through the ESPHome integration — no cloud service is involved.

Repository: https://github.com/JamesMacieira/ESPHome-Easun-SMS-Inverter

### What it provides

- PV, battery, grid, load, inverter and temperature telemetry
- Daily counters, alarms and fault decoding
- A Lite package with around 60 everyday entities
- A Full package with the documented CVTE Modbus register map and advanced
  diagnostics
- Writable inverter settings, with write confirmation in the Lite package

The packages are based on the Modbus documentation supplied by Easun. So far,
the SMS-6.2KP-W is validated; SMS-6.5KP-W-E is still being validated. Other
CVTE-based models may be compatible, but I would appreciate reports before
calling them supported.

### Important safety note

Please start with the **Lite** package. The Full package deliberately exposes
all documented writable registers, which can include factory or engineering
settings. Change one setting at a time and only when you know its effect.

### Looking for testers

If you have a compatible Easun SMS/CVTE inverter, I would love to know:

- exact model and firmware version;
- whether telemetry works correctly;
- any entities that differ from the inverter display/app; and
- a redacted ESPHome log if Modbus communication fails.

The README has wiring/configuration examples and installation instructions.
Contributions and corrections are welcome.
