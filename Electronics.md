Several [Beaglebone Blacks](http://beagleboard.org/BLACK) with a custom [[Capes of Stomping|Cape of Stomping]] are used to control the legs. The cape drives the solenoid valves for the hydraulics and passes sensor data back to the central computer via [[Ethernet|Ethernet switch]].  

Joint positions are sensed by a string potentiometer ([JX-PA-15-N12-14S-132 and JX-PA-10-N12-14S-132](http://www.unimeasure.com/obj--pdf/jx-pa.pdf), 0-1K range) attached in parallel to a hydraulic valve.


Engine Computer
===
TODO: Digital Tach
TODO: Throttle control
TODO: Engine (Oil) Temperature
TODO: Hydraulic Oil Temperature
TODO: Hydraulic Pressure Transducer

2x Hip Computer (v1)
===
6x PWM for valves
3x analog in for string pots (no voltage dividers)

6x Leg Computer
===
4x PWM for valves
1x analog in for compliant link sensor (w/ 5v to 1.8v divider)
2x analog in for string pots
1x analog in for hip string pot (v2)
TBD: 3 or 1 voltage sensor to eliminate need for 12v supply (v2)

UI
===
Joystick
E stop button for safe stop
TBD: maybe a kill-the-power E stop
Laptop / API


Beaglebone Black
===

Features
- 7x analog inputs
- 6x hardware pwms (more if bitbanging the prus)
- many gpio
- i2c, spi, various digital protocols

Needs
- clean 5V

Leg control unit needs:
- 3x analog inputs for string pots
- 1x analog inputs for the compressive link sensor
- 6x pwm outputs for valves

Leg control unit wants:
- LEDs in parallel with solenoids to monitor activation
- LED indicator light

Engine control unit needs:
- 1x pwm output for throttle
- 1x analog input for hydraulic pressure sensor
- 2x analog inputs for system voltage/current

Engine control unit wants: 2x pwm, 4x analog
- HW e-stop
- 1x analog input for tank temperature
- 1x analog input for post pump temperature
- rpm sensor (analog/digital?)
- 1x analog input for oil pressure (low priority)
- 1x analog for O2 sensor  (super low priority)
