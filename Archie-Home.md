# Modular Biped Robot Project - Archie

**NOTE: Archie is a legacy release of the Modular Biped Robot Project and is no longer supported. For the latest version, please refer to the [Latest](Home) release.**

Welcome to the Modular Biped Robot Project Wiki! 

This wiki serves as a comprehensive resource for the development and utilization of the Modular Biped Robot platform. Here, you will find detailed documentation, installation guides, usage instructions, and various other resources to help you explore this project.

## Overview

![Full project (front view)](https://github.com/dmt-labs/modular-biped/blob/archie/images/full_project_front_thumb.png)

The Modular Biped Robot Project is designed to provide a flexible and modular framework for robotics development using Python and C++ on the Raspberry Pi and Arduino platforms. It aims to enable developers, robotics enthusiasts, and curious individuals to experiment, create, and customize their own biped robots. With a range of features and functionalities and the option to add your own easily, the Modular Biped Robot Project offers an exciting opportunity to explore the world of robotics.

Archie is the original version, smaller and less stable. 

This release is no longer supported, but the detail of this version is still available for reference.

For more information on the build please see the YouTube playlist below

[Companion Robot - Archie Playlist](https://www.youtube.com/watch?v=2DVJ5xxAuWY&list=PL_ua9QbuRTv6Kh8hiEXXVqywS8pklZraT)


# 3d Print Files

The files for the smaller robot are available on Tinkercad. Please note this version is no longer maintained.
* [Tinkercad](https://www.tinkercad.com/things/63OXZasclFs-companion-robot-archie-complete)
* [STLs](https://github.com/dmt-labs/modular-biped/tree/archie/3d_prints/v2)
* Watch the build video here: [Companion Robot: Part 4 - 3D Model](https://www.youtube.com/watch?v=rwd3I7dGy_8)

# Code

The code is available in GitHub: [View and Download](https://github.com/makerforgetech/modular-biped/tree/archie)

# PCBs

There are two custom PCBs used in this version of the project. 

Both files were created in Fritzing, and the Gerber files are available in the repository:

## Upper PCB

The upper PCB connects to the Raspberry Pi and faciliates communication to the Arduino. 

https://github.com/makerforgetech/modular-biped/tree/archie/circuits/v2/Upper

![Upper PCB - Archie](https://github.com/makerforgetech/modular-biped/blob/archie/circuits/v2/Upper/Top%20Feb%202021_pcb.png)

## Lower PCB

The lower PCB connects to the Arduino and provides power and control to the servos.

https://github.com/makerforgetech/modular-biped/tree/archie/circuits/v2/Lower

![Lower PCB - Archie](https://github.com/makerforgetech/modular-biped/blob/archie/circuits/v2/Lower/Screenshot%202021-02-15%20at%2019.20.31.png)


## Contributions and Discussions

We encourage active participation, contributions, and discussions from the Modular Biped Robot community. If you have any questions, ideas, suggestions, or would like to share your experiences, you can join our [GitHub Discussions](../discussions) section dedicated to the project. It's a great place to engage with other community members, exchange knowledge, and collaborate on the development of biped robotics.

Read more here: [Community](../discussions/17)

You can also join our active [Discord Community](https://bit.ly/makerforge-community) to post your questions, share your progress, and connect with other makers.

We look forward to your participation and the exciting advancements we can achieve together in the field of modular biped robots!


## Variations

### Simplified Archie - For Animation
In addition to the `archie` branch in this repository, there is an [archie_simplified](https://github.com/makerforgetech/modular-biped/tree/archie_simplified). This new variation uses the latest source (buddy release) with some modifications to allow simple animated movement of the archie release. I used this to resurrect my archie build for events, however mine is no longer connected to the Raspberry Pi, so you may find some issues with this branch in that area. Be sure to check that your servo connections match the pins specified in `arduino_sketch/Config.h` as they may have changed from the original branch.
