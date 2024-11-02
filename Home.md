# MakerForge.tech: Modular Biped Robot

Welcome to the Modular Biped Robot Project Wiki! This project is an open source biped robot platform developed by Dan @ MakerForge.tech in collaboration with the maker community and partners around the world.

This wiki serves as a comprehensive resource for the development and utilization of the Modular Biped Robot platform. Here, you will find detailed documentation, installation guides, usage instructions, and various other resources to help you explore this project.

*NOTE: This wiki is currently under development. Errors and omissions expected*

## Overview

![Buddy Pi3 (front view)](https://github.com/makerforgetech/modular-biped/blob/develop/images/full_project_front_thumb.jpg)
![Buddy Pi5 (front view)](https://github.com/makerforgetech/modular-biped/blob/develop/images/full_project_front_pi5_thumb.jpg)

The Modular Biped Robot Project is designed to provide a flexible and modular framework for robotics development using Python and C++ on the Raspberry Pi and Arduino platforms. It aims to enable developers, robotics enthusiasts, and curious individuals to experiment, create, and customize their own biped robots. With a range of features and functionalities and the option to add your own easily, the Modular Biped Robot Project offers an exciting opportunity to explore the world of robotics.

## Versioning

There are currently several versions of this project, 

- Archie is the original version, smaller and less stable. The [detail of this version](Archie:Home) is still available only for reference. 

- The current release is Buddy, which is a larger and more stable build. **This is the build you should choose**

- Future development is ongoing on Cody, which utilises more advanced components and is designed to be more robust and capable than Buddy.

**Note: You may see references to version numbers in the software or circuits folder. Please remember that these version numbers do not correspond to the project version, but rather the version of the software or PCB design. Follow the guides in this wiki for the most up-to-date information.**

## Code

The code is available in GitHub: [View and Download](https://github.com/makerforgetech/modular-biped/tree/main)

See the Software section of the wiki for more information on the code and how to use it.

## Contributions and Discussions

We encourage active participation, contributions, and discussions from the Modular Biped Robot community. If you have any questions, ideas, suggestions, or would like to share your experiences, you can join our [GitHub Discussions](../discussions) section dedicated to the project. It's a great place to engage with other community members, exchange knowledge, and collaborate on the development of biped robotics.

Read more here: [Community](../discussions/17)

You can also join our active [Discord Community](https://bit.ly/makerforge-community) to post your questions, share your progress, and connect with other makers.

We look forward to your participation and the exciting advancements we can achieve together in the field of modular biped robots!


## Bill of Materials (BOM)

The item name or description can be used to source these parts. I have deliberately not included a supplier as we have members from all over the world and it is best to source locally where possible.

| **Item**                            | **Quantity** | **Description**                                                   | **Notes**                                                                                                                                           |
|-------------------------------------|--------------|-------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| **3D Prints**                       | MANY            | Files are available via OnShape for printing                           | See the [3D Printing](./3D-Printing) page for more information.                                                                                      |
| **Power Source and Switch**         | 1            | USB-C PD power source & selector switch (toggle, single pole double throw)                           | Allows selection between USB-C PD and 18650 batteries.                                                                                               |
| **18650 Batteries**                 | 3            | 18650 rechargeable lithium batteries                              | Connected in parallel with USB-C PD power source.                                                                                                   |
| **XL4015 Buck Converters (DC-DC)**         | 2            | Buck converter modules. 5A rated                           | Steps down voltage to 5V, one for Raspberry Pi, another for Arduino and servos.                                                                      |
| **Arduino Pro Mini**                | 1            | Microcontroller for servo control                                 | Uses custom PCB.                                                                                                                                     |
| **SG5010 Servos**                   | 6            | Standard size servos                                              | Used for legs control.                                                                                                                                |
| **TowerPro MG92B Servos**           | 3            | High-torque micro servos                                          | Used for neck, head and ear control.                                                                                                                      |
| **MPU6050 Accelerometer/Gyroscope** | 1 (optional) | MPU6050 6-axis accelerometer and gyroscope module                         | For balancing the robot. Optional.                                                                                                                   |
| **Resistors (Voltage Divider)**     | 2 (optional) | Resistors, should output no more than 5v to A0 when batteries are fully charged (or USB-C voltage set). | Used only for monitoring battery levels. |
| **Raspberry Pi**                    | 1            | Raspberry Pi 5                                             | Controls vision and other high-level functions. Uses custom PCB.                                                                                      |
| **Camera Module**                   | 1            | Raspberry Pi-compatible camera module with wide-angle lens        | For vision input. Raspberry Pi AI Camera recommended.                                                                                                                                    |
| **Buzzer**                          | 1            | 5V Buzzer - Breadboard friendly                                           | For audio output.                                                                                                                                    |
| **Neopixel LED Ring**               | 1            | Adafruit Neopixel Jewel - 7 x 5050 RGB LED with Integrated Drivers                                                    | For the robot’s eye; controlled via Raspberry Pi or Arduino.                                                                                         |
| **Custom PCB**                      | 2            | Custom PCBs for Raspberry Pi and Arduino Pro Mini               | Connects Raspberry Pi, Arduino, servos, MPU6050, and power management board. Gerber files available.                                                 |
| **90 degree header 40 pin**         | 1            | Angled Female to Male GPIO Header for Raspberry Pi5                         | For connecting Raspberry Pi to custom PCB.                                                                                                           |
| **3X4 Right Angle Male Headers**    | 2            | Used to connect the servos to the Arduino custom PCB.                         | Allows output of board to be reoriented to exit body at the correct angle.                                                                                                                 |
| **Logic Level Converter**           | 1            | Logic Level Converter - Bi-Directional (3.3V to 5V)                           | For connecting Raspberry Pi (3.3V logic) to Arduino Pro Mini (5V logic).                                                                            |
| **Headers & Connectors (JST XH, Dupont)** | Various   | 2.54mm standard headers and connectors                             | For connecting components to custom PCB. JST XH 2.54mm recommended for power-sensitive components.                                                             |
| **Wire (Various Gauges)**           | Various      | Wires in different gauges (18, 16, 14 AWG)                         | Used for power and signal connections; wire gauge depends on current requirements (see guide).                                                       |                                                                 |
| **Microwave Sensor**                | 1            | RCWL-0516 microwave sensor                                        | For detecting movement.                                                                                                                              |
| **M8 Bolts & Nuts**                 | 6      | 6X 7.5m bolts and nuts for assembly. Min length: 45mm                                    | Used for connecting 3D-printed parts and servos.                                                                                                      |
| **608ZZ Skateboard Bearings**       | 13           | ABEC-7 bearings for leg and neck pan  [8 * 22 * 7mm]                             | For smooth movement of the legs and neck.                                                                                                            |
| **693ZZ Mini Ball Bearings**        | 6            | Small double shielded bearings for hip and neck tilt [3 * 8 * 4mm] | For smooth movement of the hip and neck tilt.                                                                                                        |
| **30mm Glass Cabochon**                   | 1            | Transparent glass cover for Neopixel Jewel eye                                     | For the robot’s eye; can be purchased online.                                                                                                        |
| **Nylon Screws & Spacers**          | Various      | M3 Hex Nylon Standoff Spacer Column PCB Fixed Plastic Screws      | For assembling 3D-printed parts and components.                                                                                                      |
| **SPH0645 MEMS Microphone**         | 1            | SPH0645 MEMS Microphone                                        | For audio input.                                                                                                                                     |
| **MAX98347 Amplifier**              | 1            | MAX98347 I2S amplifier module                                              | For audio output.                                                                                                                                    |
| **3W 4 Ohm Speaker**                | 1            | Small speaker for audio output. 3W 4 Ohm                                  | For audio output.                                                                                                                                    |
| **SK6812 Neopixel**                | 5            | SK6812 Mini 3535 5050 SMD Addressable Digital RGB LED 4 pin Chip 5V                                               | SMD to attach to custom Pi PCB.                                                                                         |
| **Neopixel Driver**                | 1            | Adafruit NeoDriver - I2C to NeoPixel Driver Board - Stemma QT                                               | For controlling the Neopixels via I2C.                                                                                         |

Note: If any of this information is outdated or incomplete please let me know in the community so I can update accordingly.
