# Modular Biped Robot Project Wiki

Welcome to the Modular Biped Robot Project Wiki! 

**Note: This is a preview release of the Modular Biped Robot Project. For the latest stable release, please refer to the [Buddy](Home) version.**

This wiki serves as a comprehensive resource for the development and utilization of the Modular Biped Robot platform. Here, you will find detailed documentation, installation guides, usage instructions, and various other resources to help you explore this project.

*NOTE: This wiki is currently under development. Errors and omissions expected*

## Overview

<img width="400" alt="cody_sitting" src="https://github.com/user-attachments/assets/e9ce7fa5-5506-4695-bebf-a994c22b0a4a" />

The Modular Biped Robot Project is designed to provide a flexible and modular framework for robotics development using Python and C++ on the Raspberry Pi and Arduino platforms. It aims to enable developers, robotics enthusiasts, and curious individuals to experiment, create, and customize their own biped robots. With a range of features and functionalities and the option to add your own easily, the Modular Biped Robot Project offers an exciting opportunity to explore the world of robotics.

## Versioning

There are currently several versions of this project, 

- The current release is Buddy, which is a larger and more stable build.

- Future development is ongoing on Cody (this wiki), which utilises more advanced components and is designed to be more robust and capable than Buddy.

- Archie is the original version, smaller and less stable. This version is no longer supported, but the detail of this version is still available for reference.

## I want to build the preview release!

That's great, and I applaud your enthusiasm. However, please be aware that this is a preview release and is *still in active development**. There will be bugs, issues, and incomplete features. If you are happy to proceed, please join the community and contribute to the project.

Details of the build will be available in this section of the wiki as they are made available.

## Contributions and Discussions

We encourage active participation, contributions, and discussions from the Modular Biped Robot community. If you have any questions, ideas, suggestions, or would like to share your experiences, you can join our [GitHub Discussions](../discussions) section dedicated to the project. It's a great place to engage with other community members, exchange knowledge, and collaborate on the development of biped robotics.

Read more here: [Community](../discussions/17)

You can also join our active [Discord Community](https://bit.ly/makerforge-community) to post your questions, share your progress, and connect with other makers.

We look forward to your participation and the exciting advancements we can achieve together in the field of modular biped robots.



Yes — I can reconstruct a clean, updated wiki page from the current `develop` branch structure and module system. Based on the repo + current architecture (especially the modular system, `main.py`, `module_loader.py`, and the expanded module set), here’s a **modernised “Cody” wiki page** that reflects how the framework actually works now.

---

## 🧠 Core Architecture

### Entry Point

* `main.py`
  The central runtime responsible for:

  * Initialising the system
  * Loading configured modules
  * Managing lifecycle and execution loop

### Dynamic Module System

* `module_loader.py`
  Handles:

  * Dynamic discovery of modules
  * Dependency resolution
  * Runtime loading/unloading

This reflects a shift toward a **true plugin architecture**, where modules are no longer tightly coupled to the core system.

---

## 🧩 Module Architecture

All functionality is encapsulated in the `/modules` directory.

Each module now:

* Is self-contained
* Includes its own `README.md`
* Defines its own dependencies and configuration
* Can be enabled/disabled via configuration or `main.py`

This replaces the older monolithic documentation approach in the wiki.

### Key Design Principles

* **Loose coupling**: Modules interact via defined interfaces
* **Optional inclusion**: Remove module = remove feature
* **Scalability**: Add new modules without modifying core code
* **Hardware abstraction**: Modules encapsulate hardware-specific logic

---

## 📦 Available Modules (Cody)

Based on the current repo, modules include:

### Motion & Control

* **Animation** – Walking, turning, gestures
* **Servos / PiServo** – Servo control (Arduino + Pi)
* **Serial Connection** – Pi ↔ Arduino communication

### Perception

* **Vision** – Camera processing (IMX500 AI camera)
* **Tracking** – Object / face tracking
* **Motion Detection** – Microwave sensor input

### Interaction

* **TTS (Text-to-Speech)** – Audio output
* **Buzzer** – Tone-based feedback
* **Braillespeak** – Experimental tone-based communication
* **Translator** – Language translation

### AI & Integration

* **ChatGPT** – Natural language processing via OpenAI
* **Viam** – External robotics platform integration

### System & Utilities

* **Logging** – Debugging and telemetry
* **PiTemperature** – System monitoring
* **Neopixel** – LED feedback
* **RTLSDR** – Radio signal processing

These modules collectively define the robot’s capabilities and can be mixed depending on hardware configuration.

---

## ⚙️ Configuration & Customisation

The system is designed so that:

* Modules are initialised in `main.py`
* Features can be toggled by:

  * Removing module initialisation
  * Adjusting config files in `/config`
* Dependencies are handled per-module

This allows:

* Minimal builds (e.g. just motion + LEDs)
* Full AI-enabled builds (vision + ChatGPT + tracking)

---

## 🔌 Hardware Abstraction

Cody continues the hybrid architecture:

### Raspberry Pi

* High-level control
* AI, vision, interaction
* Module orchestration

### Arduino

* Real-time control
* Servo driving
* Sensor interfacing

Communication is handled via serial modules, maintaining separation of concerns.

---

## 🧱 Repository Structure (Simplified)

```
modular-biped/
├── modules/              # Self-contained feature modules
├── config/               # Configuration files
├── arduino_sketch/       # Arduino firmware
├── circuits/             # PCB designs
├── 3d_prints/            # Mechanical components
├── installers/           # Setup scripts
├── tests/                # Test suite
├── main.py               # Entry point
├── module_loader.py      # Dynamic module system
```

---

## 🚀 Key Improvements in Cody

Compared to earlier builds (Archie / Buddy):

### 1. True Modularity

* Independent module READMEs
* Dynamic loading system
* Reduced coupling

### 2. Expanded Feature Set

* AI integration (ChatGPT, Viam)
* Advanced vision pipeline
* Radio + sensor integrations

### 3. Better Developer Experience

* Cleaner separation of concerns
* Easier to extend and debug
* Config-driven behaviour

### 4. Hardware Flexibility

* Easier adaptation to new boards (e.g. CM5)
* Modular electronics design

---

## 🧪 Development Workflow

1. Clone the repository
2. Install dependencies:

   ```
   pip install -r requirements.txt
   ```
3. Configure modules in `/config` or `main.py`
4. Run:

   ```
   python main.py
   ```

---

## 🔧 Creating a New Module

Each module should:

* Live in `/modules/<module_name>/`
* Include:

  * `__init__.py`
  * Implementation file(s)
  * `README.md`
* Define:

  * Initialisation logic
  * Dependencies
  * Interfaces (input/output)

Then:

* Register/load via `module_loader.py`
* Initialise in `main.py`

---

## 🤝 Contributing

The modular architecture makes it easy to contribute:

* Add new modules (recommended approach)
* Improve existing modules
* Extend hardware support
* Enhance configs or tooling

---

## 📌 Notes

* The wiki is no longer the **source of truth for modules** — each module’s README is.
* Cody is an **active development branch**, so structure and APIs may evolve.
* Backwards compatibility with Buddy is not guaranteed.

---

## 🔮 Future Direction

* Improved dependency management between modules
* GUI / remote control interfaces
* Expanded AI + autonomy capabilities
* Broader hardware platform support

## Compute Module 5

The Raspberry Pi Compute Module 5 offers a smaller form-factor than that standard Raspberry Pi at the expense of the typical connectors and ports.

For the modular biped project, we don’t typically utilise the USB, ethernet, HDMI or even USB-C power connectors, and the CSI/DSI connectors for the camera are not ideally placed for the layout of the head. We also have a custom PCB that complements the Raspberry Pi, connecting to the GPIO pins and allowing support for i2s audio, neopixel support, serial connectivity and more.

For the next release of the project, the proposal is to create a 'carrier board' for the CM5, that offers a small package containing the custom connectivity and modules, while also allowing for additional functionality that is not currently possible with the current release.

### Proposal

Create a carrier board to connect to the CM5, allow for passive and active cooling of the CM5.
Add the following modules to the carrier board as discrete components, removing the need to purchase separate modules and assemble manually, and allowing for a PCBA (assembled PCB) to be produced by a PCB manufacturer.
- I2S Audio Amp
- I2S Microphone (possible two, for directional and dual channel input)
- Neopixel via SPI. GPIO support is limited on the Raspberry Pi 5 and I2C support requires an additional module. SPI may be a solution to this.
- TFT screen support via SPI. Unclear whether this can be supported alongside neopixels as they will be sharing the interface.
- GPIO breakout, for modules such as the RCWL-0516 microwave motion sensor
- I2C breakout, for I2C communication such as connection to the servo controller module
- UART breakout, for UART communication such as serial connection to the current Arduino controller board.
- Dual camera support, via CSI cable, layout so that they can be oriented easily within the head.
- Optional single USB output to support addition of modules such as the SDR dongle.

![CM5 modules](https://github.com/makerforgetech/modular-biped/blob/develop/circuits/CM5%20Modules.drawio.svg)

Additionally the board should allow 5v input from USB-C and optionally between 5 & 25v DC (this may be managed externally via the XL4015 module, or similar).

The proposal is to shrink the form factor as much as possible, including the use of smaller headers and JST connectors to minimise the footprint. Consideration should be given around wire gauge and max current required for each component.

### First steps & Challenges

Many of these modules have already been tested with the existing release using the Raspberry Pi 5, there are however a few challenges to move forward.

The migration away from modules towards discrete components introduces complexity and challenges around EM interference and testing. There will need to be research in this area as the project progresses.

SPI neopixels and TFT support has not been attempted on previous versions.

The I2S amp has not been particularly successful, with the current iteration of the project resulting in a very low volume and distorted audio quality. A higher quality speaker may solve this but investigation will be required.

### Discussions

Details of each module’s integration will be included in the GitHub discussion for the project.

Various discussions are ongoing in the community relating to new functionality. See the full list here:

[View all Cody Discussions](https://github.com/makerforgetech/modular-biped/discussions?discussions_q=label%3Arelease-cody)

## Installation Guide

Note: This is a work in progress and here fore future reference only.

1. Flash the CM5 with the Raspberry Pi OS (see this [guide](https://www.raspberrypi.com/documentation/computers/compute-module.html#flash-compute-module-emmc) and [post](https://www.makerforge.tech/posts/raspberry-pi-cm5-flash/) for details).
1. Boot into the OS. Enable Wifi, SSH, VNC (optional), SPI, I2C and Serial via `raspi-config` -> Interface Options (see [guide](https://www.raspberrypi.com/documentation/computers/configuration.html#interfacing-options)).
1. Run `apt update` and `apt upgrade` to update the OS.
1. Clone the repository from GitHub: `git clone https://github.com/makerforgetech/modular-biped.git`
1. Checkout the cm5 branch: `git checkout feature/cm5`
1. Set permissions on the install script: `chmod +x install.sh`
1. Configure the modules you'd like to install by enabling each in the config directory.
1. Run the installer script: `./install.sh`
1. Check for any error messages and additional steps required.

### Raspberry Pi AI Camera

1. Add `dtoverlay=imx500-pi5,cam0` to `/boot/firmware/config.txt` and restart.

### MEMS Microphones and MAX98357A Amp

Note: the microphones and amp require additional installation steps, these are located in the `installers` directory:

1. Run the microphone installer: `./installers/install-mics.sh`
1. Run the speech recognition installer: `./installers/install-speech-recognition.sh`
1. Run the amp installer: `./installers/install-amp.sh`

Some of these will create .flag files to prevent multiple installations. If you need to reinstall, you can delete these files.

## Feature Documentation and Unit Tests

With the help of GitHub Copilot (therefore E&OE), I have been adding documentation to the repository to help with the development of the project. Take a look at the docs folder for more information.

https://github.com/makerforgetech/modular-biped/tree/develop/docs

I am also slowly adding unit tests to the project to ensure that the code is robust and reliable. These are located in the tests folder.

https://github.com/makerforgetech/modular-biped/tree/develop/tests

# Head Wiring

![CM5 modules](https://github.com/makerforgetech/modular-biped/blob/develop/circuits/CM5HeadWiring.svg)

## Component List
- Raspberry Pi Compute Module 5
  - Heat Sink
  - External Antenna
- Raspberry Pi 5 Carrier Board (Custom PCB - https://github.com/makerforgetech/cm5-buddy-board)
  - Multilayer Ceramic Capacitors MLCC - SMD/SMT KGM05AR71C104KH NEW GLOBAL PN 16V 0.1uF A 581-KGM05AR71C104KH
  - Multilayer Ceramic Capacitors MLCC - SMD/SMT KAM05AR71C221KN NW G LOB PN 16V 220pF X7R A 581-KAM05AR71C221KN
  - Multilayer Ceramic Capacitors MLCC - SMD/SMT 10 uF 10 VDC 20% 0402 X5R
  - Single Colour LEDs SMD Red ht=0.55mm 16-100 mcd Side View
  - Single Colour LEDs True Green LED
  - Ferrite Beads 10ohm 1.10A 50mOhms 0402 Chip Bead
  - FFC & FPC Connectors 0.5MM 22 POS R/A BTTM SMT GLD
  - ICS-43434 MEMS Microphones Multi-Mode Microphone with IS Digital Output
  - Board to Board & Mezzanine Connectors BergStak 0.4mm,100 position, Receptacle,1.5mm stack height
  - Thick Film Resistors - SMD 0.1watts 1Kohms 1%
  - Thick Film Resistors - SMD 0402 100 KOhm 1% Tol AEC-Q200
  - Thick Film Resistors - SMD CRGCQ 0402 1M0 5% SMD Resistor
  - Thin Film Resistors - SMD .063W 2.2Kohms 1% 0402 50ppm
  - MAX98357 Audio Amplifiers Digital Input Class D Amplifier
  - Diode: Buffers & Line Drivers Single Gate Open Out 1.65 to 5.5V 32mA
- 4ohm Speaker Square
- JST SH 1.25mm connectors
- 12MM LED Ultra Short Momentary Push Button Switch 3-6V
- 2A DC Magnetic Pogo Pin Connector
- RCWL-0516 Microwave Motion Sensor
- GC9A01 TFT LCD Display 1.28 Inch SPI
- MPU6050 module
- Raspberry Pi Camera Module (IMX500)
- 10A Adjustable DC-DC Converter (for Raspberry Pi, set to 5V)

## Leg Components (WIP)
- Waveshare ST3215 Servo (number TBC)
- Waveshare SC09 Servo (number TBC)
- Waveshare Servo Controller Module
- XL4015 DC-DC Converter (For servos, set to 8V)


# A note on Power
If you experience power delivery issues, it may be worth running the following command in the terminal:
```
vcgencmd get_config usb_max_current_enable
```
If this is 0, it implies that the USB-C power supply is not delivering enough current to the Raspberry Pi. (this was not an issue for me, but included here for visibility).

You can run the following
```
sudo rpi-eeprom-config --edit
```
Then add
```
PSU_MAX_CURRENT=1
```
This will allow the Pi to draw 5A from the power supply, if it is capable of delivering this.

To remove current throttling to USB ports (if you have any) You can add the following line to `/boot/firmware/config.txt`:
```
usb_max_current_enable=1
```
[More information and context](https://www.youtube.com/watch?v=PddIeZP-wgw)


# Modular Architecture Overview
The Modular Biped Robot Project is built around a flexible, modular Python framework. Each hardware or software feature is encapsulated in a module, which can be enabled, configured, or extended independently. This approach allows for rapid development, customization, and easy integration of new capabilities.

## Key Modules
- BaseModule: The foundation for all modules, providing unified messaging, logging, and topic subscription. Extending this class ensures consistency and reduces boilerplate for new modules.
- MessagingService: Abstracts communication protocols (e.g., pypubsub, MQTT), enabling modules to publish and subscribe to events using a unified interface.
- ModuleLoader: Dynamically loads modules based on YAML configuration files, supporting environment-based filtering and dependency injection.
- Controller & XboxController: Interfaces with game controllers (Xbox, PlayStation) for real-time robot control. Supports dynamic button/axis mapping and modifier buttons for advanced control schemes.
- ControllerHandler: Maps controller input to robot actions using flexible YAML configuration, supporting scaling, remapping, and multiple mapping sets.
- BusServo & I2CServo: Provides interfaces for controlling servos via serial bus or I2C, including calibration, centering, and pose management.
- MPU6050: Integrates the MPU6050 sensor for accelerometer and gyroscope data, with error handling and continuous data streaming.
- Neopixel (NeoPx): Controls NeoPixel LEDs using GPIO, I2C, or SPI protocols, supporting color changes, flashlight mode, and compatibility with different Raspberry Pi versions.
- Personality: Adds interactive behaviors and personality to the robot, responding to events with animations, sounds, and LED changes.
- Sensor: Interfaces with motion sensors using gpiozero, publishing motion events and supporting continuous testing.
- ChatGPT: Integrates OpenAI GPT models for conversational capabilities, allowing the robot to respond to speech inputs and trigger animations.
- RTLSDR: Interfaces with RTL Software Defined Radio for wireless data reception and event handling.
- TelegramBot: Connects the robot to Telegram, enabling command handling and messaging via the Telegram API.
- TFTDisplay: Manages TFT display graphics, supporting drawing, clearing, and backlight control.

## Configuration & Extensibility
Each module is configured via a YAML file in the config directory, specifying enablement, parameters, and dependencies.

Modules can be customized, extended, or replaced by editing their configuration or subclassing BaseModule.

The system supports environment-based filtering, so modules can be enabled only for specific hardware setups or development environments.

## Recent Changes & Additions
Improved environment filtering for module loading.

Enhanced controller mapping with support for dynamic remapping and scaling.

Expanded servo calibration and demonstration features.
Unified messaging and logging across all modules.
