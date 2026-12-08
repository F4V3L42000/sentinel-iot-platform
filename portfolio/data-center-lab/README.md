# Infrastructure monitoring lab — proposed project

**Status: planned learning project, not a deployed data center system.**

Build a low-voltage ESP32 monitoring demonstrator for temperature, humidity, simulated equipment health and incident handling. Use simulated readings when real hardware is unavailable.

## Architecture
ESP32 / simulated sensors → local telemetry → dashboard → alert log.

## Validation plan
- Normal operating conditions
- Temperature threshold and recovery hysteresis
- Sensor disconnection or invalid value
- Network interruption and recovery
- Timestamped event logs and escalation notes

## Safety and scope
Use isolated low-voltage hardware only. No live industrial circuits or production systems. AWS, Linux and network integration are future learning milestones.
