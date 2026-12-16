[简体中文](README.md) | **English**

# MicroDuck BoBo IMU Module

> Six-axis IMU module that presents itself as a Dynamixel 2.0 device

## Overview

This directory holds the PCB design files of the **IMU (inertial measurement unit) module** of the MicroDuck BoBoRedesign project. The module makes a six-axis IMU sensor appear as a **Dynamixel 2.0 protocol device**, so it connects straight to the MicroDuck servo bus and needs no extra communication interface.

> **Version note:** The latest version (imu_to_dxl) is based on [kissqy/Microduck-kissqy](https://github.com/kissqy/Microduck-kissqy). Thanks to kissqy for the hardware and firmware design.

## Design Files

| File / directory | Description |
|------|------|
| `MicroDuck-BoBo-IMU-2026-09-22.epro2` | First version of the IMU module, LCEDA Pro project file |
| `MicroDuck-kissqy-imu_to_dxl-2026-10-15.epro2` | IMU-to-Dynamixel version (latest), LCEDA Pro project file |
| `firmware/` | IMU module firmware: a `.bin` file ready to flash and the full firmware package |

### Firmware Files

| File | Description |
|------|------|
| `imu_to_feetech_ReVA_FT6_SYNC15_UART_IRQ_v1.bin` | IMU-to-Feetech protocol firmware (Rev.A, FT6 servos, UART IRQ mode, v1) |
| `Microduck-Robotd-FT6-R17.tar.gz` | Full firmware package (with the Feetech FT6 servo adaptation, R17) |

## Opening the Project

The design was made in **LCEDA Pro (嘉立创 EDA 专业版)**.

1. Download and install [LCEDA Pro](https://lceda.cn/page/download)
2. Open the program and choose **File → Open Project**
3. Select `MicroDuck-BoBo-IMU-2026-09-22.epro2`

> **Note:** The file is in `.epro2` format. It opens only in the **Pro** edition of LCEDA; the standard (Std) edition cannot read it.

## Features

- **Six-axis IMU sensor** — accelerometer and gyroscope together, for attitude sensing
- **Dynamixel 2.0 compatible** — on the bus the module looks like a standard Dynamixel 2.0 device, so existing Dynamixel libraries can read and write it
- **Plug and play** — the communication layer of the main controller firmware needs no change; IMU data travels in Dynamixel protocol frames

## Version History

| Version | Date | Notes |
|------|------|------|
| v20261015 | 2026-10-15 | Added the IMU-to-Dynamixel version (imu_to_dxl) and improved the communication protocol |
| v20260922 | 2026-09-22 | First version: six-axis IMU presented as a Dynamixel 2.0 device |
