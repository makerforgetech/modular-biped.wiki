This project utilises 3D printed parts to assemble the bipedal robot structure. The files for these are available on OnShape, and can be downloaded from there. The links below will take you to the relevant OnShape documents.

OnShape currently offers a free account which can be used to view and download the files. If you wish to edit the files, you will need to create an account and copy the files to your own workspace.

# Raspberry Pi 5 Support

There is a video series on the progress integrating the new Raspberry Pi 5:
[Pi 5 Build Logs](https://www.youtube.com/playlist?list=PL_ua9QbuRTv4hSXOWlezwGkKHAmydy9SN)

# Overview

This project utilises 3D printed parts to assemble the bipedal robot structure. The files for these are available on OnShape, and can be downloaded from there. The links below will take you to the relevant OnShape documents.

OnShape currently offers a free account which can be used to view and download the files. If you wish to edit the files, you will need to create an account and copy the files to your own workspace.

It is recommended to print the project in PLA+ or PETG for better durability, but PLA can also be used for prototyping. The parts are designed to be printed without supports, but some may require minimal supports depending on your printer and settings.

## Bearings and other components

In addition to the 3D printed parts you will need bearings for the joints. The diameter of the bearings has been chosen to assist in availability, as these bearings are commonly available.

Leg and neck pan bearing: 13X 608ZZ Skateboard Bearings ABEC-7 [8 * 22 * 7mm]
Hip and neck tilt bearings: 6X Mini Ball Bearings 693ZZ Small Double Shielded Bearing [3 * 8 * 4mm]

In addition, 6X 7.5mm diameter bolts (with nuts) should be used to assemble the legs, minimum length of 45mm.

The rest of the components are assembled using nylon screws and spacers: "M3 Hex Nylon Standoff Spacer Column PCB Fixed Plastic Spacing Screws".

The LED eye is covered  with a single cabochon, which can be purchased from eBay or other online stores.

Required electronics will be listed in the [Electronics](./Electronics) page.

## Assembly Guide

The assembly of the full robot has been created in OnShape to assist in the build process. This can be viewed [here](
https://cad.onshape.com/documents/5c336876b11e22a4443f6784/w/87dbcbcd662012116f39d4c8/e/4835b0c4a5edc49489370a7c?renderMode=0&uiState=6722704ec0dd8d4c24e660bb).

<img src="https://github.com/user-attachments/assets/7e4e237a-b0ad-447f-82b3-af950bd478ea" alt="Assembly - Buddy Full" width="500">

## 3d Printed Parts (Bill of Materials)

| Item     | Quantity | Name                 |
|----------|----------|----------------------|
| 1        | 1        | Neck Assembly        |
| 1.1      | 1        | Body Assembly        |
| 1.1.1    | 1        | Battery Front Panel  |
| 1.1.2    | 1        | Battery Left Panel   |
| 1.1.3    | 1        | Battery Panel        |
| 1.1.4    | 1        | Battery Right Panel  |
| 1.1.5    | 1        | Cradle               |
| 1.1.6    | 2        | Large Shelf          |
| 1.1.7    | 1        | Large Shelf (clone)  |
| 1.1.8    | 1        | Left Side Panel      |
| 1.1.9    | 1        | Mount                |
| 1.1.10   | 1        | Mount (mirror)       |
| 1.1.11   | 1        | Power Back           |
| 1.1.12   | 1        | Power Front          |
| 1.1.13   | 1        | Right Side Panel     |
| 1.1.14   | 1        | Switch Face          |
| 1.1.15   | 1        | Voltmeter            |
| 1.2      | 1        | PanServoMount        |
| 1.3      | 1        | ServoArm             |
| 1.4      | 1        | ServoArmExt          |
| 1.5      | 1        | ServoHorn            |
| 1.6      | 1        | Support              |
| 1.7      | 1        | Support (mirror)     |
| 2        | 1        | Head Assembly        |
| 2.1      | 1        | Camera Cap           |
| 2.2      | 1        | DCDC Mount           |
| 2.3      | 1        | Ear Inner            |
| 2.4      | 1        | Ear Outer            |
| 2.5      | 1        | Face                 |
| 2.6      | 1        | Lens                 |
| 2.7      | 1        | Lower                |
| 2.8      | 1        | Middle               |
| 2.9      | 1        | Servo Mount          |
| 2.10     | 1        | Upper (reduced)      |
| 3        | 1        | Leg Assembly         |
| 3.1      | 2        | Gear Support         |
| 3.2      | 2        | Gear Support Shim    |
| 3.3      | 2        | Outer Spacer         |
| 3.4      | 4        | Servo Mount          |
| 3.5      | 2        | Servo Mount Spacer   |
| 3.6      | 2        | Leg v3 v24           |
| 3.7      | 1        | Bearing Spacer       |
| 3.8      | 1        | Lower Drive          |
| 3.9      | 1        | Screw Spacer         |
| 3.10     | 3        | Herring1.55.18t.mnt  |
| 3.11     | 1        | Drive (full - 1.55)  |
| 4        | 1        | Right Leg Assembly   |
| 4.1      | 2        | Gear Support         |
| 4.2      | 2        | Gear Support Shim    |
| 4.3      | 2        | Outer Spacer         |
| 4.4      | 4        | Servo Mount          |
| 4.5      | 2        | Servo Mount Spacer   |
| 4.6      | 2        | Leg v3 v24           |
| 4.7      | 1        | Bearing Spacer       |
| 4.8      | 1        | Lower Drive          |
| 4.9      | 1        | Screw Spacer         |
| 4.10     | 3        | Herring1.55.18t.mnt  |
| 4.11     | 1        | Drive (full - 1.55)  |


## Build guide

There is a build guide available on the YouTube channel that covers assembly of the head and leg components.

[Head](https://youtu.be/66SGubPOMCs)

[Leg](https://youtu.be/5eHr3Pgxeqw)

## Leg
<img src="https://github.com/makerforgetech/modular-biped/blob/develop/images/assembly_leg.png" alt="Assembly - Buddy Leg" width="600">

### Latest Update
_A complete rebuild of the leg section to improve the design_
* [Leg v4](https://cad.onshape.com/documents/d0bb4171e835cc48fa703b2a/w/eca89ef3de77390d65a160cd/e/d1c771da49dd5adf32169eb6) - Includes an improved version of the leg joint with variables that can be used to adjust the size around different servos.

This version uses 40mm M3 metal bolts and captive nuts to hold the leg joint together as a single piece making it easier to assemble and more robust.

### Original Parts
_These are the original parts for the leg section, but have been replaced by the v4 update above_
* [Leg section](https://cad.onshape.com/documents/46babc57cdef50f20c7ebba6/w/c11c84cb309bf5409ce133af/e/647a417445ee8c7f2ce613f6?renderMode=0&uiState=64678074db4550293037a269) - Holds servos and connects joints. 4 needed per leg
* [Spacer](https://cad.onshape.com/documents/ab748a2b165e4eea5c977daf/w/929bb3141ea8d9c0f7d0c582/e/c7e2339d28faee9684c316cf) - Attaches between `leg section` and `drive` or `inner drive`. 4 needed per leg
* [Screw spacer](https://cad.onshape.com/documents/8adf24c49ce63d65933d7627/w/e37f0e6c40d6e09f576e6c94/e/2f2365a2d3372cc114461cef]) - Covers bolt covering space between `inner drive` and `leg section` or `foot section`. 2 needed per leg
* [Gear](https://cad.onshape.com/documents/dd158c8136aa0317c2836d51/w/d14983a92ae9d07bb0b741c5/e/63ea18a64170e88b4efe58dd) - Attaches to servos. 
  * Recommended to use the `Herring1.55.18t.pressure` part with the original servo horn attached via small screws. 
  * `Herring1.55.18t.mnt` also available which connects without a horn, but this fails easily. 3 needed per leg
* [Drive](https://cad.onshape.com/documents/005ddb7860106e5f5ac60ff9/w/ad0e5f1a8a99c4f5d5be6684/e/3bbb6054228b8790fdf2428e) - attaches to top of outer `leg section`, connects to `gear` on servo. 2 needed per leg
* [Foot section](https://cad.onshape.com/documents/6bdea9d78ca794fc5980c81f/w/abb4bca46bd580990a37e3b2/e/ff72ab93e70c3dfa145b6b7d) - Holds foot servo. 2 needed per leg.
* [Inner drive](https://cad.onshape.com/documents/beb1d230395254f656d794b7/w/7f808c8e64cc582de46ccdd7/e/3502c3ac70de450d91658cc5) - Used to support `leg section` against joint bolt. 2 needed per leg
* [Bearing spacer](https://cad.onshape.com/documents/6b175e5963a0141d02beda68/w/98c9d5af0610e27eebf17251/e/5ed793595ebe872247717c8c) - Inserts between inner bearing and `inner drive`. 2 needed per leg.

## Hip
* [Bearing spacer](https://cad.onshape.com/documents/6b175e5963a0141d02beda68/w/98c9d5af0610e27eebf17251/e/5ed793595ebe872247717c8c) - Inserts between inner bearing and `inner drive`. 1 needed per hip.
* [Inner drive](https://cad.onshape.com/documents/beb1d230395254f656d794b7/w/7f808c8e64cc582de46ccdd7/e/3502c3ac70de450d91658cc5) - Used to support hip against joint bolt. 1 needed per hip
* [Screw spacer](https://cad.onshape.com/documents/8adf24c49ce63d65933d7627/w/e37f0e6c40d6e09f576e6c94/e/2f2365a2d3372cc114461cef]) - Covers bolt covering space between `inner drive` and `leg section`. 1 needed per hip
* [Drive (half)](https://cad.onshape.com/documents/ee6e6ec783ad8e1aa3bc701b/w/cdbdc9ad5f0b4e83141fa995/e/c303017df28be465e49cad6a) -  Attaches to `hip joint upper`. 1 needed per hip

**Note**: If you find that the servo gear collides with the hip because it is too close (depending on your servo), you can use one of the 'Bearing Spacer' parts to move the leg away from the hip slightly to allow room for better alignment. 

Just add the 'Bearing spacer' in between the 'Drive (half)' and the 'Leg section' on the hip joint.

This isn't included in the default configuration assembly, but is a good solution to this problem suggested by the community. 

## Body

<img src="https://github.com/makerforgetech/modular-biped/blob/develop/images/assembly_body.png" alt="Assembly - Buddy Body" width="600">

* [Body](https://cad.onshape.com/documents/2847233f33aab45fe405538e/w/bee9409e13e5a847e8629e19/e/4955af09cbb743f37936c9fa) - Current design for body and hip joint. Attach `hip` components above.

## Neck & Head

<img src="https://github.com/makerforgetech/modular-biped/blob/develop/images/assembly_head.png" alt="Assembly - Buddy Head" height="400">
<img src="https://github.com/makerforgetech/modular-biped/blob/develop/images/assembly_neck.png" alt="Assembly - Buddy Neck" height="400">

* [Neck](https://cad.onshape.com/documents/27949bbbbc5bafd6cf0f743b/w/44ee3f569cea75dd32ed1d65/e/9ccf5cf1105a5c7e92339433) - Attaches to body and houses two micro servos (recommended MG92b). Note that this version must be attached with glue. There is a community variation available that allows for a more permanent attachment.

### Head (Pi 5)
_The latest version of the head to accommodate the Raspberry Pi 5 and custom PCB_
* [Head v4](https://cad.onshape.com/documents/2ff2b42ab754d3580a946425/w/3232eb421d270cc65bbd5055/e/6669b5a071858383fde77b3c) - This is the current version to accommodate the Raspberry Pi 5 and new custom PCB.

### Head (Pi 3b+)
_The previous version of the head to accommodate the Raspberry Pi 3b+ and custom PCB_
* [Head](https://cad.onshape.com/documents/f4233124bf0c2cd12a0ce5e7/w/d35a21e8d93e060ed6f0ebe6/e/e8920e0b2d6baf6d7a5ec662) - Attaches to neck. Ignore outer shell component as this is WIP. Screws need to be added to mount on neck. This is an export from Fusion 360.

## Community Variations

The following files have been created by the community as variations on this design. The verified flag indicates that the design has been printed and tested by another community member besides the creator.

| Part   | Image | Creator | Verified? | Files | Note |
|--------|-------|---------|-----------|-------|------|
|Neck    | <a href="https://github.com/user-attachments/assets/2cd9a73c-b4fd-4420-8804-8448f96ad4a4"><img src="https://github.com/user-attachments/assets/2cd9a73c-b4fd-4420-8804-8448f96ad4a4" alt="eighty-neck" width="300"></a>     | eightyFJ |           | <a href="https://cad.onshape.com/documents/3cfaa6653cffb8cc4c657db9/w/5656238860596da242f1fb81/e/4170537082a573f77b232253">OnShape</a>    | Improvement to neck to allow more permanent attachment to body. Mirror in slicer to print right side |
|Face    | ![Screenshot 2025-04-06 153817](https://github.com/user-attachments/assets/9db5b1dd-131d-41dd-88e6-5db0f2f185d9) | eightyFJ | | <a href="https://cad.onshape.com/documents/3cfaa6653cffb8cc4c657db9/w/5656238860596da242f1fb81/e/8dc2f6e2b4e9334e3bca7a13">OnShape</a> | Improvement to face to allow AI camera to fit more cleanly |

