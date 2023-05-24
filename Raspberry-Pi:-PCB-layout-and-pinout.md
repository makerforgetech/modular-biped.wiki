# PCB Layout

![PCB layout](https://github.com/dmt-labs/modular-biped/blob/develop/circuits/v2/Upper/Top%20Feb%202021_pcb.png)

# Pins in use

The following shows the pins in use on the Raspberry Pi using the custom PCB. See the [wiki](https://github.com/dmt-labs/modular-biped/wiki) for more information on the features.

```
   LLC+MEMS - 3V3  (1) (2)  5V - Power
            GPIO2  (3) (4)  5V
            GPIO3  (5) (6)  GND
            GPIO4  (7) (8)  GPIO14 - TX/RX
     Ground - GND  (9) (10) GPIO15 - TX/RX
           GPIO17 (11) (12) GPIO18 - MEMS
  Buzzer - GPIO27 (13) (14) GND
           GPIO22 (15) (16) GPIO23
              3V3 (17) (18) GPIO24
           GPIO10 (19) (20) GND
            GPIO9 (21) (22) GPIO25
           GPIO11 (23) (24) GPIO8
              GND (25) (26) GPIO7
            GPIO0 (27) (28) GPIO1
            GPIO5 (29) (30) GND
            GPIO6 (31) (32) GPIO12 - Neopixels
  Motion - GPIO13 (33) (34) GND
    MEMS - GPIO19 (35) (36) GPIO16
Shutdown - GPIO26 (37) (38) GPIO20 - MEMS
       MEMS - GND (39) (40) GPIO21
```