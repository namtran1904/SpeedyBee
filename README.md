# SpeedyBee Master 3X — Custom Flight Controller (MasterH743)

Custom Flight Controller designed for 3.5-inch quadcopters, targeting advanced control systems research using an **ArduPilot Hybrid** approach.

## Baseline Configuration (Rev B.1)
- **MCU**: STM32H743VIT6 (LQFP100)
- **Mounting**: 25.5 × 25.5 mm (SpeedyBee Master 3X Frame)
- **Stack Envelope**: ≤ 11 mm
- **IMU**: ICM-42688-P (SPI1)
- **Logging**: MicroSD via SDMMC1 4-bit
- **Motor Outputs**: TIM1 CH1–CH4 (DShot / Bidirectional DShot)

## Project Status & Roadmap
- [x] **Gate 1**: Firmware Verification & DMA Resolver (`MasterH743` Target Built Successfully) — **PASSED**
- [ ] **Gate 2**: Schematic Design & BoM Management — **In Progress**
- [ ] **Gate 3**: 6-Layer PCB Layout & 3D Clearance Check
- [ ] **Gate 4**: Hardware Fabrication & Thrust Stand Testing
- [ ] **Gate 5**: Bench Bring-up (Power, Sensors, Logging, Peripherals)
- [ ] **Gate 6**: Baseline Flight Validation with Stock ArduPilot
- [ ] **Gate 7**: Custom Control Algorithm Research & Quantitative Evaluation

## Repository Structure
- `docs/` — Project specifications, technical roadmap, and pin mapping notes.
- `firmware/` — Verified ArduPilot board definitions (`hwdef.dat`, `hwdef-bl.dat`) and compiled binaries.
- `hardware/` — Schematics, PCB layouts, and 3D mechanical models (Coming soon).
