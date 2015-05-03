Several [Beaglebone Blacks](http://beagleboard.org/BLACK) with a custom [[Capes of Stomping|Cape of Stomping]] are used to control the legs. The cape drives the solenoid valves for the hydraulics and passes sensor data back to the central computer via [[Etherenet|Ethernet switch]].  

The [[Main Controller]] will be an [Odroid-XU3](http://www.hardkernel.com/main/products/prdt_info.php?g_code=G140448267127&tab_idx=1) running Linux.  

Joint positions are sensed by either a string potentiometer ([JX-PA-15-N12-14S-132 and JX-PA-10-N12-14S-132](http://www.unimeasure.com/obj--pdf/jx-pa.pdf), 0-1K range) attached in parallel to a hydraulic valve or a magnetic rotary sensor [AS5048A](http://ams.com/jpn/content/download/438523/1341157/file/AS5048_Datasheet.pdf) measuring the rotation of magnet affixed to the pin of the joint.

Beaglebone Black
===

Features
- 7x analog inputs
- 8x hardware pwms (more if bitbanging the prus)
- many gpio
- i2c, spi, various digital protocols

Needs
- clean 5V

Leg control unit needs: 3x analog, 6x pwm
- 3x analog inputs for string pots
- 6x pwm outputs for valves

Leg control unit wants:
- 6x analog inputs for monitoring current draw of solenoids
- LEDs in parallel with solenoids to monitor activation
- LED indicator light
- HW e-stop

Engine control unit needs: 1x pwm, 3x analog
- 1x pwm output for throttle
- 1x analog input for hydraulic pressure sensor
- 2x analog inputs for system voltage/current

Engine control unit wants: 2x pwm, 4x analog
- HW e-stop
- 1x analog input for tank temperature
- 1x analog input for post pump temperature
- rpm sensor (analog/digital?)
- 1x analog input for oil pressure (low priority)
- 2x pwm outputs for hydraulic oil cooling fans
- 1x analog for O2 sensor

It would be nice to use the same board for leg and engine control. One option is:
- bring out all 7x analog input (with optional voltage dividers, referenced to ADC_GND)
- bring out 6x pwms (either pru or hw) that optionally go through mosfets
- expect a clean 12V input (that will be used as valve voltage) regulate down to 5V