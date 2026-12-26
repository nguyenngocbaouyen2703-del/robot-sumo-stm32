# Autonomous Sumo Robot (STM32F103C8 · Keil MDK-ARM · Autodesk Inventor)

Autonomous combat sumo robot project powered by an **STM32F103C8** microcontroller (ARM Cortex-M3) configured with **Keil uVision MDK-ARM / STM32Cube HAL**, paired with custom mechanical parts designed in **Autodesk Inventor**.

> **Note:** The original `Core/` firmware source files (`main.c`, headers, `.ioc`) were lost during a Windows reinstall before this repo was created. Preserved artifacts here include the **Keil uVision project configuration (`SUMO.uvprojx`)** and **4 Autodesk Inventor CAD parts (`.ipt`)**.

## Demo

<!-- TODO: Replace with build photos, CAD assembly renders, or match video -->
- *Coming soon: CAD assembly screenshots & test media (`media/`)*

## System Architecture

```text
[Opponent Sensors] ──┐
                     ├──▶ [STM32F103C8 (HAL: ADC/DMA, TIM, I2C, GPIO)] ──▶ [Motor Driver] ──▶ [DC Motors]
[Line/Edge Sensors] ─┘
```

### Verified Hardware & Toolchain (from `SUMO.uvprojx`)
- **Microcontroller:** **STM32F103C8** (ARM Cortex-M3, 64 KB Flash / 20 KB RAM, 8 MHz clock)
- **IDE / Toolchain:** **Keil uVision MDK-ARM** (`ARM-ADS`, `Keil.STM32F1xx_DFP.2.4.1`)
- **Firmware Framework:** **STM32Cube HAL** (`USE_HAL_DRIVER`, `STM32F103xB`) — configured entry: `Core/Src/main.c` (**Embedded C**)
- **Configured HAL Peripherals:** `ADC` + `DMA`, `TIM` (PWM / timing), `I2C`, `GPIO` / `EXTI`
- **Mechanical CAD:** **Autodesk Inventor** (4 `.ipt` part files in `hardware/cad/`)
- **Sensors & Actuators:** *(TODO: list exact opponent/line sensors, motor driver, motors, and battery)*

## Control Logic (FSM Overview)

1. **Startup / Wait:** Safety countdown before entering active combat.
2. **Search (Scan):** Sweep rotation until an opponent is detected within range.
3. **Attack:** Full-speed drive toward target while maintaining heading.
4. **Edge Recovery:** Immediate reverse + turn when the arena boundary line is detected.

## Repository Structure

```text
robot-sumo-stm32/
├── firmware/
│   └── MDK-ARM/
│       └── SUMO.uvprojx      # Preserved Keil uVision project configuration (STM32F103C8)
├── hardware/
│   ├── cad/
│   │   ├── Part9_v4.ipt      # Autodesk Inventor part file
│   │   ├── Part10.ipt        # Autodesk Inventor part file
│   │   ├── Part11.ipt        # Autodesk Inventor part file
│   │   └── Part12.ipt        # Autodesk Inventor part file
│   └── bom.md                # Bill of Materials
├── schematics/               # Wiring diagram & PCB schematics
├── docs/                     # Design notes, FSM diagram, tuning logs
├── media/                    # Build photos, CAD renders & match demo GIFs
└── README.md
```

## Key Learnings & Engineering Challenges

- *Lesson learned:* Always version-control embedded firmware on GitHub early to protect against local OS reinstalls.
- *TODO: Add 1–2 technical lessons from hardware/CAD design and sensor/motor tuning.*

## Author

**Nguyen Ngoc Bao Uyen** — Robotics & AI Student, CTD – UEH