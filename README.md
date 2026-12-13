# Hexapod Controller PCB

Custom controller PCB for an 18-DOF hexapod robot, designed in KiCad. The board brings the power distribution, servo driver connections, and sensor interfaces of the robot together on one board, replacing loose point-to-point wiring.

> **Status:** Work in progress. Schematic and board layout are under active development.

## Overview

The hexapod has six legs with three servo-driven joints each (coxa, femur, tibia), giving 18 actuated degrees of freedom. A Raspberry Pi Zero 2 W controls all servos, sensors, and the camera. This PCB distributes power from the battery to the servos and electronics and connects everything to the Pi.

This board is part of a final year design project at the National University of Sciences and Technology (NUST), Islamabad.

## Features

- Mounting and header connection for a Raspberry Pi Zero 2 W
- Servo control through two PCA9685 16-channel PWM drivers over I2C
  - Driver 1 (address 0x40): legs 1 to 3
  - Driver 2 (address 0x41): legs 4 to 6
- Three separately regulated servo power rails (buck converters A, B, and C), each supplying two legs (six servos)
- Dedicated 5 V supply for the Raspberry Pi and logic from a 3 A UBEC
- ADS1115 analog-to-digital converter for analog sensors
- MQ-4 methane sensor interface
- Buzzer module interface
- Shared output-enable line (GPIO17) for both PCA9685 drivers, with a pull-up resistor
- Fuses, main power switch, and bulk capacitors on the power inputs
- Test points for the main rails: +5V, GND, VS_A, VS_B, VS_C, and 3V3

## Repository Structure

```
.
├── hexapod_pcb v3.kicad_pro    # KiCad project file
├── hexapod_pcb v3.kicad_sch    # Schematic
├── hexapod_pcb v3.kicad_pcb    # Board layout
├── [library folder]/           # Custom symbols and footprints
├── gerbers/                    # Manufacturing files
├── docs/                       # Schematic PDF, board renders, images
└── bom.csv                     # Bill of materials
```

[Edit this tree so it matches the actual files and folders in your repository.]

## Opening the Project

1. Install [KiCad](https://www.kicad.org/download/).
2. Clone the repository:

   ```bash
   git clone https://github.com/mominahaq/hexapod-controller-pcb.git
   ```

3. Open `hexapod_pcb v3.kicad_pro` in KiCad.

The project uses custom symbols and footprints stored in the project library, so keep the library files in the same folder as the project.

## Power Architecture

```
3S LiPo (12.6 V max)
   |
 Fuse (40 A) -> Main switch
   |
   +-- Buck A (VS_A) -> Servos, legs 1-2
   +-- Buck B (VS_B) -> Servos, legs 3-4
   +-- Buck C (VS_C) -> Servos, legs 5-6
   |
   +-- UBEC 5 V (3 A fuse) -> Raspberry Pi and logic
```

Each buck converter input has a 1000 uF capacitor, and the 5 V rail has bulk capacitance close to the Pi.


## Servo Mapping

| Driver | I2C address | Legs | PWM channels |
|---|---|---|---|
| PCA9685 #1 | 0x40 | 1, 2, 3 | 0 to 8 |
| PCA9685 #2 | 0x41 | 4, 5, 6 | 0 to 8 |

Each leg uses three channels in the order coxa, femur, tibia.

## Manufacturing

1. Open the board file in KiCad and run **Design Rules Check** with no errors.
2. Use the files in `gerbers/` (or regenerate them from **File > Fabrication Outputs > Gerbers**, plus the drill files).
3. Upload the Gerbers as a zip to your PCB manufacturer.
4. Order settings: [layers], [thickness, e.g. 1.6 mm], [copper weight], [surface finish, e.g. HASL].


## Images
<img width="1167" height="602" alt="image" src="https://github.com/user-attachments/assets/726d9c02-1d37-4993-a569-610aabb6d665" />
<img width="980" height="565" alt="image" src="https://github.com/user-attachments/assets/11229cf5-85d0-4288-80b4-e53c42593766" />


## Related Repositories

- [hexapod-mujoco-sim](https://github.com/mominahaq/hexapod-mujoco-sim): MuJoCo simulation of the same 18-DOF hexapod

## Author

**Momina Haq**
Mechanical Engineering, National University of Sciences and Technology (NUST), Islamabad

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
