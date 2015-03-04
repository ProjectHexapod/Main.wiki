Several [Beaglebone Blacks](http://beagleboard.org/BLACK) with a custom [Capes of Stomping](https://github.com/ProjectHexapod/Main/tree/master/electronics/Cape_of_Stomping) are used to control the legs. The cape contains:

- Solenoid drivers for controlling the hydraulic valves
- ADCs for reading in string potentiometer sensors
- a digital bus (i2c/spi) for reading magnetic rotary sensors
- Ethernet for receiving commands

Joint positions are sensed by either a string potentiometer (part number?) attached in parallel to a hydraulic valve or a magnetic rotary sensor [AS5048A](http://ams.com/jpn/content/download/438523/1341157/file/AS5048_Datasheet.pdf) measuring the rotation of magnet affixed to the pin of the joint.