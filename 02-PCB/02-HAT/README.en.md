[简体中文](README.md) | **English**

# MicroDuck BoBo HAT Driver Board

> Expansion board for the Radxa ZERO 3W — servo driving and power management

## Overview

This directory holds the PCB design files of the **HAT driver board** of the MicroDuck BoBoRedesign project. The board is an expansion board for the Radxa ZERO 3W. It drives the servo bus, manages power and provides the IMU interface, and is one of the core hardware parts of the MicroDuck control system.

> **Version note:** The latest version (Rev.A) is based on [kissqy/Microduck-kissqy](https://github.com/kissqy/Microduck-kissqy). Thanks to kissqy for the hardware design.

## Design Files

| File | Description |
|------|------|
| `Microduck-kissqy-HAT_REVA_SCH_2026-10-15.epro2` | HAT driver board Rev.A schematic, LCEDA Pro project file (latest) |

## Opening the Project

The design was made in **LCEDA Pro (嘉立创 EDA 专业版)**.

1. Download and install [LCEDA Pro](https://lceda.cn/page/download)
2. Open the program and choose **File → Open Project**
3. Select `Microduck-kissqy-HAT_REVA_SCH_2026-10-15.epro2`

> **Note:** The file is in `.epro2` format. It opens only in the **Pro** edition of LCEDA; the standard (Std) edition cannot read it.

## Features

- **Servo bus driver** — Dynamixel 2.0 protocol bus communication, for up to 15 servos
- **Power management** — stable power distribution for the Radxa ZERO 3W and the servos
- **IMU interface** — an I2C IMU connector that takes the BoBo IMU board directly
- **Plug and play** — fits the 40-pin header of the Radxa ZERO 3W, with no extra wiring

## Version History

| Version | Date | Notes |
|------|------|------|
| Rev.A | 2026-10-15 | First version, with servo driving, power management and the IMU interface |
