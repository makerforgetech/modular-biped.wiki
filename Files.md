This project utilises 3D printed parts to assemble the bipedal robot structure. The files for these are available on OnShape, and can be downloaded from there. The links below will take you to the relevant OnShape documents.

OnShape currently offers a free account which can be used to view and download the files. If you wish to edit the files, you will need to create an account and copy the files to your own workspace.

# Version 4

There is a video series on the progress integrating the new Raspberry Pi 5:
[Pi 5 Build Logs](https://www.youtube.com/playlist?list=PL_ua9QbuRTv4hSXOWlezwGkKHAmydy9SN)

Version 4 utilises the same files from Version 3 with the exception of the following:

* [Head v4](https://cad.onshape.com/documents/2ff2b42ab754d3580a946425/w/3232eb421d270cc65bbd5055/e/6669b5a071858383fde77b3c) - This is the current version to accommodate the Raspberry Pi 5 and new custom PCB.

* [Leg v4](https://cad.onshape.com/documents/d0bb4171e835cc48fa703b2a/w/eca89ef3de77390d65a160cd/e/d1c771da49dd5adf32169eb6) - Includes a better version of the leg joint with variables that can be used to adjust the size around different servos.

# Version 3

This project utilises 3D printed parts to assemble the bipedal robot structure. The files for these are available on OnShape, and can be downloaded from there. The links below will take you to the relevant OnShape documents.

OnShape currently offers a free account which can be used to view and download the files. If you wish to edit the files, you will need to create an account and copy the files to your own workspace.

## Bearings and other components

In addition to the 3D printed parts you will need bearings for the joints. The diameter of the bearings has been chosen to assist in availability, as these bearings are commonly available.

Leg and neck pan bearing: 13X 608ZZ Skateboard Bearings ABEC-7 [8 * 22 * 7mm]
Hip and neck tilt bearings: 6X Mini Ball Bearings 693ZZ Small Double Shielded Bearing [3 * 8 * 4mm]

In addition, 6X 7.5mm diameter bolts (with nuts) should be used to assemble the legs, minimum length of 45mm.

The rest of the components are assembled using nylon screws and spacers: "M3 Hex Nylon Standoff Spacer Column PCB Fixed Plastic Spacing Screws".

The LED eye is covered  with a single 16mm cabochon, which can be purchased from eBay or other online stores.

Required electronics will be listed in the [Electronics](./Electronics) page.

## Build guide

There is a build guide available on the YouTube channel that covers assembly of the head and leg components.

[Head](https://youtu.be/66SGubPOMCs)

[Leg](https://youtu.be/5eHr3Pgxeqw)


## Leg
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

## Body
* [Body](https://cad.onshape.com/documents/2847233f33aab45fe405538e/w/bee9409e13e5a847e8629e19/e/4955af09cbb743f37936c9fa) - Current design for body and hip joint. Attach `hip` components above.

## Neck & Head
* [Neck](https://cad.onshape.com/documents/27949bbbbc5bafd6cf0f743b/w/44ee3f569cea75dd32ed1d65/e/9ccf5cf1105a5c7e92339433) - Attaches to body and houses two micro servos (recommended MG92b).
* [Head](https://cad.onshape.com/documents/f4233124bf0c2cd12a0ce5e7/w/d35a21e8d93e060ed6f0ebe6/e/e8920e0b2d6baf6d7a5ec662) - Attaches to neck. Ignore outer shell component as this is WIP. Screws need to be added to mount on neck. This is an export from Fusion 360.

# Version 2
The files for the smaller robot are available on Tinkercad. Please note this version is no longer maintained.
* [Tinkercad](https://www.tinkercad.com/things/63OXZasclFs)
* [STLs](https://github.com/dmt-labs/modular-biped/tree/v2/3d_prints/v2)
* Watch the build video here: [Companion Robot: Part 4 - 3D Model](https://www.youtube.com/watch?v=rwd3I7dGy_8)