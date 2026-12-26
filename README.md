# Autonomous Sumo Robot (STM32 · C++ · CAD)

Autonomous combat sumo robot project featuring **STM32** embedded firmware written in **C++** and custom **CAD** mechanical design.

> **Status:** Structure ready — source code, CAD files, schematics, and match media will be uploaded here.

## Demo

<!-- TODO: Replace with a short GIF/video thumbnail of a real match or test run -->
- *Coming soon: arena test video / match GIF (`media/`)*

## System Architecture

```text
[Opponent Sensors] ──┐
                     ├──▶ [STM32 MCU (C++ Firmware / FSM)] ──▶ [Motor Driver] ──▶ [DC Motors]
[Line/Edge Sensors] ─┘
```

### Planned / Current Tech Stack
- **Microcontroller:** STM32 *(TODO: add exact model, e.g., STM32F103C8T6 / STM32F4)*
- **Language / Toolchain:** C++ *(TODO: add STM32CubeIDE / PlatformIO / HAL)*
- **Mechanical Design:** Custom CAD chassis & wedge *(TODO: add SolidWorks / Fusion 360 / FreeCAD)*
- **Sensors & Actuators:** *(TODO: list opponent sensors, edge sensors, motor driver, battery)*

## Control Logic (FSM Overview)

1. **Startup / Wait:** Safety countdown before entering active combat.
2. **Search (Scan):** Sweep rotation until an opponent is detected within range.
3. **Attack:** Full-speed drive toward target while maintaining heading.
4. **Edge Recovery:** Immediate reverse + turn when the arena boundary line is detected.

## Repository Structure

```text
robot-sumo-stm32/
├── firmware/          # STM32 C++ source code, headers & build config
├── hardware/
│   ├── cad/           # Mechanical CAD sources & exported STEP/STL files
│   └── bom.md         # Bill of Materials (motors, driver, sensors, power)
├── schematics/        # Wiring diagram & PCB schematics
├── docs/              # Design notes, FSM diagram, tuning logs
├── media/             # Build photos, CAD renders & match demo GIFs
└── README.md
```

## Key Learnings & Engineering Challenges

- *TODO: Add 2–3 concrete lessons (e.g., sensor noise filtering, PWM motor control tuning, center-of-gravity & wedge geometry iterations).*

## Build & Flash Instructions

*TODO: Add build & flash steps once firmware source is uploaded.*

## Author

**Nguyen Ngoc Bao Uyen** — Robotics & AI Student, CTD – UEH