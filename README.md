# Autonomous Sumo Robot (STM32F103C8 · Keil MDK-ARM · Autodesk Inventor)

Autonomous combat sumo robot project powered by an **STM32F103C8** microcontroller (ARM Cortex-M3) configured with **Keil uVision MDK-ARM / STM32Cube HAL**, paired with custom mechanical parts designed in **Autodesk Inventor**.

> **Status:** Keil uVision project (`SUMO.uvprojx`) and 4 Autodesk Inventor CAD parts (`.ipt`) uploaded. Core firmware source files (`Core/Src/main.c`, headers, `.ioc`), wiring schematics, and match media coming next.

## Demo

<!-- TODO: Replace with a short GIF/video thumbnail of a real match or CAD assembly render -->
- *Coming soon: CAD assembly screenshot & arena test video (`media/`)*

## System Architecture

```text
[Opponent Sensors] ──┐
                     ├──▶ [STM32F103C8 (HAL: ADC/DMA, TIM, I2C, GPIO)] ──▶ [Motor Driver] ──▶ [DC Motors]
[Line/Edge Sensors] ─┘
```

### Verified Hardware & Toolchain
- **Microcontroller:** **STM32F103C8** (ARM Cortex-M3, 64 KB Flash / 20 KB RAM, 8 MHz clock)
- **IDE / Toolchain:** **Keil uVision MDK-ARM** (`ARM-ADS`, `Keil.STM32F1xx_DFP.2.4.1`)
- **Firmware Framework:** **STM32Cube HAL** (`USE_HAL_DRIVER`, `STM32F103xB`) — source entry: `Core/Src/main.c` *(awaiting source upload)*
- **Configured HAL Peripherals:** `ADC` + `DMA`, `TIM` (PWM / timing), `I2C`, `GPIO` / `EXTI`
- **Mechanical CAD:** **Autodesk Inventor** (`.ipt` part files in `hardware/cad/`)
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
│   ├── MDK-ARM/
│   │   └── SUMO.uvprojx      # Keil uVision project configuration (STM32F103C8)
│   └── Core/                 # (Next: main.c, stm32f1xx_it.c, headers)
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

- *TODO: Add 2–3 concrete lessons (e.g., sensor noise filtering with ADC/DMA, PWM motor control tuning, center-of-gravity & mechanical iterations).*

## Build & Flash Instructions

1. Open `firmware/MDK-ARM/SUMO.uvprojx` in **Keil uVision 5** (with `Keil.STM32F1xx_DFP.2.4.1` pack installed).
2. Ensure `Core/` and `Drivers/` from STM32CubeMX generation are placed next to `MDK-ARM/`.
3. Build (`F7`) and flash to **STM32F103C8** via ST-Link (`F8`).

## Author

**Nguyen Ngoc Bao Uyen** — Robotics & AI Student, CTD – UEH