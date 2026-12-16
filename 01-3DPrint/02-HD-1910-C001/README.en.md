[简体中文](README.md) | **English**

# HD-1910-C001 Feetech Servo 3D-Printed Shell

> MicroDuck shell models for 3D printing, built around the Feetech HD-1910-C001 servo

## Overview

This directory holds the **Feetech-servo 3D-printed shell** models of the MicroDuck BoBoRedesign project, made to fit the **Feetech HD-1910-C001** servo.

> **Version note:** The current version is ported from [kissqy/Microduck-kissqy](https://github.com/kissqy/Microduck-kissqy). Thanks to kissqy for the model design. This project keeps improving on that version.

## Current Status

- **Confirmed to work** — printed and assembled for real; the structure and the assembly have no known problems
- **Plates arranged** — the models are sorted by print color and material, ready to print
- **Safe to print** — go ahead and try it

## File Layout

The folder and file names are Chinese. The tree below gives each name as it is on disk, with its meaning.

```
02-HD-1910-C001/
└── stl模型/          # STL models, sorted by color / material
    ├── TPU部分/      # TPU parts (flexible material)
    ├── 支撑部分/     # Support parts (structural)
    ├── 橙色部分/     # Orange parts (shell)
    ├── 躯体部分/     # Body parts (main shell)
    └── 黑色部分/     # Black parts (structural)
```

### Model Groups

| Group | Description | Parts |
|-------|-------------|-------|
| `TPU部分/` | Flexible parts, printed in TPU | Left sole, right sole, roller |
| `支撑部分/` | Structural supports | Left / right hip roll, left / right knee support, head rotation, face (IMX219 camera version, `脸-IMX219.stl`), left / right neck mount |
| `橙色部分/` | Orange shell parts | Left / right foot, left / right foot plate, beak, head integration plate, left / right roller bracket, eyes |
| `躯体部分/` | Main body shell | Left / right shell, left / right hip cover, head cover, battery bay (M2.5 screws, Hub combination), battery back plate (reinforced for the banana board, takes a 1.6 mm Hub), banana-shaped PCB latch |
| `黑色部分/` | Black structural parts | Left / right hip fixing plate, left / right hip rotation, left / right leg fixing plate, head tilt, head integration cover (fits the HAT connector), torso base, plus `.dxf` / `.dwg` drawings for the leg hardware and the rear support |

## Printing Advice

- **Shell parts (orange / black / body / support):** PLA or PETG, 0.2 mm layer height, 20% infill or more
- **TPU parts (soles / roller):** TPU of 85A–95A hardness, 0.2 mm layer height, 15%–20% infill
- **Supports:** turn them on where the model needs them; tree supports leave fewer marks on the surface

## Acknowledgments

- Thanks to [kissqy](https://github.com/kissqy) for the model base in [Microduck-kissqy](https://github.com/kissqy/Microduck-kissqy)
- Thanks to [fanhao375](https://github.com/fanhao375) for the early reference in [microduck-replica](https://github.com/fanhao375/microduck-replica)
