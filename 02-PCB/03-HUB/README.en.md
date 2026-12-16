[简体中文](README.md) | **English**

# MicroDuck BoBo Servo Hub Board

> Board that merges the servo buses and steadies the power supply

## Overview

This directory holds the PCB design files of the **servo Hub power board** of the MicroDuck BoBoRedesign project. The board merges four servo buses into one and connects that one to the HAT. It carries larger capacitors, which reduce the reboots and power cuts caused by the voltage dropping when the servos move.

## Design Files

| File | Description |
|------|------|
| `MicroDuck-Hub-v2-20261202.epro2` | Servo Hub board v2, LCEDA Pro project file (2026-12-02) |

## Opening the Project

The design was made in **LCEDA Pro (嘉立创 EDA 专业版)**.

1. Download and install [LCEDA Pro](https://lceda.cn/page/download)
2. Open the program and choose **File → Open Project**
3. Select `MicroDuck-Hub-v2-20261202.epro2`

> **Note:** The file is in `.epro2` format. It opens only in the **Pro** edition of LCEDA; the standard (Std) edition cannot read it.

## Features

- **Bus merging** — four servo buses become one, which connects to the HAT
- **Power improvement** — larger capacitors hold the supply steady while the servos move, so the duck does not reboot or lose power
- **Works with the HAT** — used together with the driver board in `02-HAT/`; it does not replace the HAT

## Version History

| Version | Date | Notes |
|------|------|------|
| v2 | 2026-12-02 | Current project, `MicroDuck-Hub-v2-20261202.epro2` |
