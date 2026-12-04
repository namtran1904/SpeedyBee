Dự án thiết kế Flight Controller custom cho Drone 3.5 inch phục vụ nghiên cứu thuật toán điều khiển (ArduPilot Hybrid).

## Cấu hình cơ sở (Rev B.1):
- **MCU**: STM32H743VIT6 (LQFP100)
- **Mounting**: 25.5 × 25.5 mm (Frame SpeedyBee Master 3X)
- **Stack envelope**: ≤ 11 mm
- **IMU**: ICM-42688-P (SPI1)
- **Logging**: MicroSD qua SDMMC1 4-bit
- **Motor**: TIM1 CH1–CH4 (DShot / BDShot)

## Trạng thái:
- [x] **Gate 1**: Xác thực Firmware & DMA Resolver (PASSED)
- [ ] **Gate 2**: Thiết kế Schematic & Quản lý BoM (In progress)
