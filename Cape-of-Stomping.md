The Cape of Stomping is a custom Beaglebone cape designed for the Beaglebone Black.  

Stompy will use 9 BeagleBone Blacks fitted with Capes of Stomping.  There will be one on each leg populated with 4 solenoid drivers, 2 string pot connections, and a SPI interface for driving the thigh and knee actuators and reading the compliant link deflection.  Two will be located on the chassis for driving the hip yaw pistons.  These two will be populated with 6 solenoid drivers and 3 string pot connections.  The final BeagleBone will also be located on the chassis. It will be a bare-bones board with only 2 solenoid drivers, and will be used for controlling the pump bypass valves.  

An additional Cape will be produced for test purposes.  The test Cape will have the current sensors for pressure transducers populated, and the voltage sense will not be used.  

# Header 1
## Header 2
### Power Requirements
Each Joint Controller draws a maximum of 4A at 12V.  
The Beaglebone runs on 5V. It BeagleBone draws max ~400mA.  
The solenoids run on 12V. Each solenoid draws 1.2A when powered.  A maximum of 3 solenoids can be on at one time per Beaglebone, and a maximum of 18 solenoids can be on for the whole robot. 
