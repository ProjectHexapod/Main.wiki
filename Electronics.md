Several [Beaglebone Blacks](http://beagleboard.org/BLACK) with a custom [[Capes of Stomping|Cape of Stomping]] are used to control the legs. The cape drives the solenoid valves for the hydraulics and passes sensor data back to the central computer via [[Etherenet|Ethernet switch]].  

The [[Main Controller]] will be an [Odroid-XU3](http://www.hardkernel.com/main/products/prdt_info.php?g_code=G140448267127&tab_idx=1) running Linux.  

Joint positions are sensed by either a string potentiometer ([JX-PA-15-N12-14S-132 and JX-PA-10-N12-14S-132](http://www.unimeasure.com/obj--pdf/jx-pa.pdf), 0-1K range) attached in parallel to a hydraulic valve or a magnetic rotary sensor [AS5048A](http://ams.com/jpn/content/download/438523/1341157/file/AS5048_Datasheet.pdf) measuring the rotation of magnet affixed to the pin of the joint.

String pots
===
