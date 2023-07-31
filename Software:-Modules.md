# Battery monitor
Both external and software integrated via the arduino serial connection
The battery monitor uses analog input from pin A0 to read the voltage of the battery. This is then compared to a minimum value. If the value is lower than the minimum the arduino will send a signal to the pi to shut down. This reference value must be adjusted depending on your supply voltage and battery type.

# Buzzer
A buzzer is connected to GPIO 27 to allow for tones to be played in absence of audio output (see Neopixel below).
https://github.com/gumslone/raspi_buzzer_player.git

# Motion Sensor
An RCWL-0516 microwave radar sensor is equipped on GPIO 13

# Stereo i2s MEMS Mics
GPIO 18, 19 and 20 allow stereo MEMS microphones as audio input
```
Mic 3V to Pi 3.3V
Mic GND to Pi GND
Mic SEL to Pi GND (this is used for channel selection, connect to either 3.3V or GND)
Mic BCLK to BCM 18 (pin 12)
Mic DOUT to BCM 20 (pin 38)
Mic LRCL to BCM 19 (pin 35)
```
https://learn.adafruit.com/adafruit-i2s-mems-microphone-breakout/raspberry-pi-wiring-test


```
cd ~
sudo pip3 install --upgrade adafruit-python-shell
wget https://raw.githubusercontent.com/adafruit/Raspberry-Pi-Installer-Scripts/master/i2smic.py
sudo python3 i2smic.py
```

####Test
`arecord -l`
`arecord -D plughw:0 -c2 -r 48000 -f S32_LE -t wav -V stereo -v file_stereo.wav`

_Note:_ See below for additional configuration to support voice recognition

# Hotword

The original hotword detection utilised Snowboy, which is now discontinued. The files are still available in this repo:

https://github.com/dmt-labs/modular-biped/blob/feature/PR29_review/modules/hotword.py contains the module from this framework.

https://github.com/dmt-labs/modular-biped/tree/feature/PR29_review/modules/snowboy contains the original snowboy functionality.

https://github.com/dmt-labs/modular-biped/tree/feature/PR29_review/modules/snowboy/resources/models contains the trained models that can be used as keywords. It may be possible to find more online.

A guide on training new models exists [here](https://github.com/Kitt-AI/snowboy/issues/693)

# Speech Recognition
Trigger word for voice recognition (currently not used):
https://snowboy.kitt.ai/

Speech recognition is enabled whenever a face is visible. 
Ensure that the `device_index` specified in `modules/speechinput.py` matches your microphone. 

See `scripts/speech.py` to list input devices and test. See below for MEMS microphone configuration

# Serial communication with Arduino

In order to use the Raspberry Pi’s serial port, we need to disable getty (the program that displays login screen)

`sudo raspi-config ->  Interfacing Options -> Serial -> "Would you like a login shell to be accessible over serial" = 'No'. Restart`

# Neopixel

## Neopixel driver module
WS1820B support is included via the Pi GPIO pin 12. Unfortunately to support this you must disable audio on the Pi. (see the [discussion](https://github.com/dmt-labs/modular-biped/discussions/19)). For this reason we support neopixels using an i2c to neopixel driver [example](https://learn.adafruit.com/adafruit-neodriver-i2c-to-neopixel-driver/overview)

## Neopixel direct
If you would like to use neopixels without the driver (and without audio output), set the pin in the config to `12` and set `i2c` to `False`. The application must also be executed with `sudo`

https://learn.adafruit.com/neopixels-on-raspberry-pi/python-usage

# Live Translation
The live translation module `translation.py` allows live translation of logs and TTS output via google translate.

Call `translate.request(msg)` and optionally specify the source and destination languages.

The `config/translation.yml` specifies the default languages.

# Text to Speech

Using a speaker module connected to the headphone output [Example](https://thepihut.com/products/adafruit-stemma-speaker-plug-and-play-audio-amplifier-ada3885?variant=30679065985086) you can enable text-to-speech.

Enable the module then fire a `tts` event with a `msg` text value. This will be output as audio. Live translate is also integrated with this feature.

```
pub.sendMessage('tts', msg='This is a test')
```