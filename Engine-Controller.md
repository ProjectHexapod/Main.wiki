The Engine Controller is based on an [Adafruit Feather 32u4](https://www.adafruit.com/product/2771) board. 
Moving to ESP8266?

Code is located at [https://github.com/braingram/StompyLegControl/blob/master/examples/on_stompy_body_imu/on_stompy_body_imu.ino](https://github.com/braingram/StompyLegControl/blob/master/examples/on_stompy_body_imu/on_stompy_body_imu.ino)

### Functions

#### Hydraulic Oil Temperature
Using [Adafruit MAX31856](https://www.adafruit.com/product/3263) thermocouple amplifier 

#### Digital Tachometer
The engine controller uses a [CoilX](https://wiki.autosportlabs.com/CoilX) board from AutoSport Labs to digitize the coil pulse. This provides an engine speed reading. 

#### Hydraulic Pressure Transducer
There is a pressure transducer in the hydraulic manifold.

#### IMU
There is also a [Prop Shield](https://www.pjrc.com/store/prop_shield.html) IMU module.

#### Future functions
TODO: Throttle control  
TODO: Engine (Oil) Temperature  