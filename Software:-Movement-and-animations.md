# Introduction

The movement of the leg and neck servos is managed directly by the Arduino. The range of each servo is defined in code and can be callibrated manually.

The Arduino can assume complete control of the robot's movement, or can receive instructions via serial from the Pi or other SBC.

# Sending Instructions Over Serial

In order to send instructions to the Arduino for movement, the Raspberry Pi utilises the `robust_serial` library wrapped in a custom module located within `modules/arduinoserial.py`.

[Arduino Serial Module](https://github.com/makerforgetech/modular-biped/blob/develop/modules/arduinoserial.py)

To make this easier to interact with, the wrapper pubsub topics `servo:[identifier]:mvabs` and `servo:[identifier]:mv` can be used for absolute and relative servo positioning respectively.

[Servo Module](https://github.com/makerforgetech/modular-biped/blob/develop/modules/actuators/servo.py)

`pub.sendMessage('servo:[identifier]:mvabs', percentage)`: Move servo `[identifer]` to an absolute position (0 - 100)
`pub.sendMessage('servo:[identifier]:mv', percentage)`: Move servo `[identifer]` to a position relative to the current position (0 - 100)


Identifiers are defined as the index in the `config/servos.yml`:

```
servos:
  conf:
    leg_l_hip: { id: 0, pin: 9, range: [20, 160], start: 19 }
    leg_l_knee: { id: 1, pin: 10, range: [5, 175], start: 12 }
    leg_l_ankle: { id: 2, pin: 11, range: [40, 180], start: 52 }
    leg_r_hip: { id: 3, pin: 6, range: [20, 160], start: 93 }
    leg_r_knee: { id: 4, pin: 7, range: [5, 175], start: 190 }
    leg_r_ankle: { id: 5, pin: 8, range: [40, 180], start: 88 }
    tilt: { id: 6, pin: 2, range: [60, 120], start: 50 }
    pan: { id: 7, pin: 3, range: [30, 150], start: 50 }
```

[Servo Config](https://github.com/makerforgetech/modular-biped/blob/develop/config/servos.yml)

For example, the above can be used to manage precise servo movement, such as object tracking:

`pub.sendMessage('servo:pan:mv', percentage=[amount])`
`pub.sendMessage('servo:tilt:mv', percentage=[amount])`

This approach delegates pin management, servo identification and range management to the configuration file.

# Animations

As servo positioning can be complex, a preset list of animations are available via the `animate` pubsub topic.

`pub.sendMessage('animate', action='celebrate')`

Each animation is stored in the `animations` directly, simply pass the name of the `.json` to the `animate` topic's `action` parameter.

[Directory of Animations](https://github.com/makerforgetech/modular-biped/tree/develop/animations)

[Animation Module](https://github.com/makerforgetech/modular-biped/blob/develop/modules/animate.py)

# Servo control via ArduinoSerial

The Servo module utilises the [ArduinoSerial](https://github.com/makerforgetech/modular-biped/blob/develop/modules/arduinoserial.py) module to send instructions to the Arduino.

When initialised, the ArduinoSerial module allows data to be sent to the Arduino via serial, using the pubsub topic `serial`, passing an identifier and message:

`pub.sendMessage('serial', type, identifier, message)`

Note: The Servo module maps the identifier to an ID automatically. If interacting with the servos directly via the `serial` topic this must be done manually. The identifier is not the pin, the mapping to pin from ID takes place in the Arduino ServoManager sketch.

## Message types

The following types are possible:

- `ArduinoSerial.DEVICE_SERVO`: Instructions for servo movement
- `ArduinoSerial.DEVICE_SERVO_READ`: Instructions for servo movement, relative to current position.
- `ArduinoSerial.DEVICE_PIN`: Instruction to change pin value
- `ArduinoSerial.DEVICE_PIN_READ`: Read pin value (such as battery voltage)
- `ArduinoSerial.DEVICE_LED`: Instructions for neopixels connected to the Arduino (not currently in use)

## Servo Movement

When a servo type is passed (either absolute or relative), the identifier should include the identifier of the servo or list of identifiers to move.

The message should then be a value between 0 and 100 representing the percentage value (or change, if relative) of the servo.

# Examples

```
from pubsub import pub
from modules.config import Config
from modules.arduinoserial import ArduinoSerial
from modules.actuators.servo import Servo
from modules.animate import Animate

animate = Animate()

# Arduino connection
serial = ArduinoSerial()

servos = dict()
servo_conf = Config.get('servos','conf')
for key in servo_conf:
    s = servo_conf[key]
    servos[key] = Servo(s['pin'], key, s['range'], s['id'], start_pos=s['start'])

# Head
# Full Left
pub.sendMessage('servo:pan:mvabs', percentage=0)
sleep(2)
# Full Right
pub.sendMessage('servo:pan:mvabs', percentage=100)
sleep(2)
# Center
pub.sendMessage('servo:pan:mvabs', percentage=50)
sleep(2)
# Up
pub.sendMessage('servo:tilt:mvabs', percentage=100)
sleep(2)
# Down
pub.sendMessage('servo:tilt:mvabs', percentage=0)
sleep(2)
# Center
pub.sendMessage('servo:tilt:mvabs', percentage=50)
sleep(2)
# Shake Head
pub.sendMessage('animate', action='head_shake')
sleep(2)

# Legs
# Stand
pub.sendMessage('animate', action='stand')
sleep(2)
# Sit
pub.sendMessage('animate', action='sit')
sleep(2)
```