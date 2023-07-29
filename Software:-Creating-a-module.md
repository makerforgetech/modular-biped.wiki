The python framework is designed to allow modules to be added as needed to extend and modify functionality and behaviours.

# Modules

The `modules` directory contains the current list of modules available on the framework.

A module contains the following:
- A class definition, defining the name of the module
- An `__init__` method to initialise the module on creation
- A `loop` method typically used to trigger behaviour during the loop cycle
- Module specific functions

## Example Module

Let's take a look at the Sensor example below. Comments have been added to explain the functionality.

```
import pigpio // Import the PiGPIO library for pin access
from pubsub import pub // Import the pubsub module to subscribe to the loop event

class Sensor:
    def __init__(self, pin, **kwargs):
        self.pi = kwargs.get('pi', pigpio.pi()) // Create a reference to the PiGPIO instance
        self.pin = pin // Define the pin the sensor is attached to
        self.value = None // Store the current value of the sensor
        pub.subscribe(self.loop, 'loop:1') // Subscribe to the loop published by main each cycle

    def loop(self):
        if self.read():
            pub.sendMessage('motion') // If the sensor detects motion, send a message for other modules to act upon

    def read(self):
        self.value = self.pi.read(self.pin) // Read the value of the sensor's pin
        return self.value
```

This shows the basic structure of the module.


## Creating the module config
- Create the python module
- Create a corresponding `.yaml` file in the `config` directory.
- Populate the file with your module configuration parameters
- Add a `docs` section that includes the following:
  - `description` of the module
  - `events` including `pub` and `sub` with details of published and subscribed events
```
module_name:
    pin: 12 #This must be the name of the pin parameter if present
    something_else: value 
    docs:
      description: "Your module description"
      events:
        sub:
          - eventtopic:
              description: "Description of event."
              args:
                - name: type
        pub:
          - eventtopic:
              description: "Description of event."
              args:
                - name: type
```

The `config.py` script will import all yaml files in this directory and merge them into a single config, accessible via `Config.get([module], [parameter])`. Ensure that your name does not conflict with other existing modules.



## Module interaction

The main interaction between the module and the program's `main.py` file, and between modules, is via events. This removes any dependencies on other modules and allows all modules to have the potential to interact.

## Loading a module

To determine which of the modules are loaded at runtime, the `main.py` file is configured to initialise each module with a single line:

`motion = Sensor(Config.MOTION_PIN, pi=gpio)`

In some cases the initilsation is made conditional, using a flag or value set in `modules/config.py`:

```
if Config.MOTION_PIN is not None:
        motion = Sensor(Config.MOTION_PIN, pi=gpio)
```

## Disabling a module

This implementation approach means that if the framework was used without a motion sensor, the constant `MOTION_PIN` could simply be set to `None` and the motion code would not be executed. It also means any behaviour that would normally be triggered by the event `motion` being fired would never execute, but there would not be any missing dependencies causing errors at runtime.

## Triggering periodic behaviour within a module (loop event)
There are several events that are fired periodically during the execution of the code.
- `loop`: published once every loop of the `main.py` code.
- `loop:1`: published every second
- `loop:30`: published every 30 seconds
- `loop:60`: published every 60 seconds
- `loop:nightly`: published at a set time every night.

This varying frequency allows different behaviours to be scheduled with the appropriate frequency. For example a motion detector may need to execute each `loop` or each second, but a battery monitor may only require execution every 60 seconds`. Similarly, a backup script may only execute every night, when there is less likely to be demand on the system.

