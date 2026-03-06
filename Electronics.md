# Overview

The project attempts to modularise the various electronic elements to allow each to be modified or upgraded depending on your specific requirements.

![Electronic modules diagram](https://github.com/user-attachments/assets/a8e4cfea-6a75-4390-9edb-e6e7ac3f7a04)

![Photo reference of arduino PCB](https://github.com/user-attachments/assets/a1b32945-c042-4f37-bbc6-91d92c6bd16f)


Broadly speaking, the project requires the following components. I have included some example amazon listings, but please shop around for the best price or availability, or buy local if you can.
- A power source and switch (reference 8 and 9 above). I use a [USB-C PD](https://www.amazon.co.uk/Detector-Regulator-Terminal-Notebook-Removable/dp/B0BLN9DBVN/ref=sr_1_3?crid=2AU80O136Q8ZA&keywords=usb+c+pd+module&qid=1692031854&sprefix=usbc+pd+module%2Caps%2C85&sr=8-3) that allows the selection of input voltage. As I also have 3 18650 batteries connected, my switch allows me to select between the two power sources.
- Two [buck converters](https://www.amazon.co.uk/TECNOIOT-XL4005-Adjustable-Lithium-Charger/dp/B07KFNN5WX/ref=sr_1_3?crid=2HNVFKVX5D7PP&keywords=XL4005&qid=1692031897&sprefix=xl4005%2Caps%2C83&sr=8-3) (DC-DC) (One shown in reference 7 above) to step down the voltage to 5V for the Pi and for the arduino / servos. Separate buck converters are used to allow the Pi to be disconnected and powered independently, and to minimise any interference between the two systems.
- An [Arduino Pro Mini](https://www.amazon.co.uk/Fasizi-Enhancement-16MHz-Arduino-Module/dp/B09Z29T62F/ref=sr_1_3?crid=31ELO7XTU45C7&keywords=arduino+pro+mini+5v&qid=1692031936&sprefix=arduino+pro+mini+5v%2Caps%2C85&sr=8-3) with custom PCB to control the servos. Attached at reference 4  above.  
  - 9 [SG5010](https://www.amazon.co.uk/goods4less-BPSCP-155-MC02062-IT/dp/B01EK8OL3E/ref=sr_1_6?crid=10OL03426FAY7&keywords=SG5010&qid=1692031721&sprefix=sg5%2Caps%2C139&sr=8-6) servos for the legs. Attached at reference 6 above. 
  - 2 TowerPro MG92B servos for the neck and head + an additional servo for the ear. Attached at reference 6 above. 
  - An [MPU6050](https://www.amazon.co.uk/AZDelivery-MPU-6050-Gyroscope-Accelerometer-including/dp/B07TKLYBD6/ref=sr_1_1_sspa?crid=2BA5V6I1O7SIH&keywords=GY-521&qid=1692031793&sprefix=gy-521%2Caps%2C103&sr=8-1-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY&psc=1) accelerometer / gyroscope (optional- used to balance the robot). Attached below the Arduino on the other side of the board in position reference 4 shown above. 
  - 2 resistors for the voltage divider. (optional - only used for the battery monitor, see below). Attached to board in position reference 5 above. 
  - A Raspberry Pi with custom PCB to control the related components.
  - A camera module. Mine uses a wide angle lens (used for vision input)
  - A buzzer (used for audio output)
  - A neopixel LED ring for the eye
  - A logic level converter to allow the Pi to communicate with the Arduino and neopixels. Wires to supply input power to the DC-DC converter in the head, and the uart connection to the logic level converter in the head attach at reference position 2 above. 
  - A microwave sensor to detect movement. (RCWL-0516)
  - A coral TPU accelerator for the Pi. (optional but recommended for Pi 3).
  - A MEMS I2S microphones (SPH0645)
  - SK6812 neopixels for the head PCB 

Reference position 1 shows the power input for the board, 5v, ground and the unaltered power to be sent to the pi via the connectors in position 2 of the diagram. 

Reference position 3 is just a voltage monitor which shows the current input voltage to monitor the battery. 

# PCBs

See the [Arduino](./Arduino) page for details on the Arduino PCB pinout.
See the [Raspberry Pi](./Raspberry-Pi) page for details on the Raspberry Pi PCB pinout.

The PCBs can be ordered and printed by uploading the gerber files to an appropriate PCB printing service.

See this discussion for more information on the head PCB: https://github.com/makerforgetech/modular-biped/discussions/64

## Battery Monitor

The battery monitor is a simple voltage divider that allows the Arduino to monitor the battery voltage. This is useful to prevent the batteries from being over-discharged. The voltage divider is connected to the Arduino's analog input and the battery voltage is calculated.

WARNING: The values chosen of the resistors should ensure the output to the Arduino is no more than 5v to A0 when batteries are fully charged (or USB-C voltage set).

Note: this is optional as the software for this is not currently in use.

## Headers and connections

All generic headers use a standard spacing (2.54MM). This is compatible with Dupont or JST XH connectors as well as many others.

I recommend using JST connectors where swapping the polarity would damage components (everywhere except the servos).

## Wire gauge (thickness)

To prevent insufficient current supply or damage to components, ensure that the wire gauge is sufficient for the current draw. The following table is a rough guide:

| Max Current (A) | Wire gauge (AWG) |
| ----------- | ---------------- |
| 3           | 18               |
| 4           | 16               |
| 5           | 14               |
| 6           | 12               |

# Using different components

The project is designed to be modular and allow for the use of different components. The following are some examples of how this can be achieved.

## Using a different microcontroller

The Arduino Pro Mini can be replaced with any other microcontroller that supports the required number of PWM outputs. The PCB can be modified to support this by changing the pinout and adding the required components.

## Using a different SoC

The Raspberry Pi can be replaced with any other SoC that supports the required number of GPIO pins. The PCB can be modified to support this by changing the pinout and adding the required components.

## Using different servos or other components

Refer to the stall torque of the servos specified above to determine if the replacement servos would be appropriate. This will depend on the overall weight of your robot and the angular torque required for each joint.
Other components can be substituted as needed, but ensure that the pinout is a match and the voltage and current requirements are met.

## Contributing to the project

If you have a modification to the PCBs or guide that you would like to share with the community, please submit a pull request or post a discussion for review. We'd love to see any changes or improvements you have made!