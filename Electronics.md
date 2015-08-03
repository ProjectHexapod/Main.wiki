##Main Computer
A [[Main Computer]] located in the [[console]] collects user input and coordinates the motion of the robot.  It communicates via [[Ethernet|Ethernet switch]] with [[leg controllers|Leg Controller]] and [[hip controllers|Hip Controller]], which drive the [[solenoid valves]] for the [[hydraulics]] and collect sensor data from the [[string pots|String Pots]] and [[compliant link sensor]]. The leg and hip controllers consist of [[Beaglebone Blacks]] with [[custom expansion capes| Cape of Stomping]].  

##Engine Controller
An [[engine controller|Engine Controller]] is also located in the console.  It controls the [[pump bypass valves|Hydraulics#pump-bypass-valves]] and throttle, and monitors the tachometer, engine (oil) temperature, hydraulic oil temperature, and hydraulic pressure.   

##Pilot Controls
The [[pilot controls|Console#pilot-controls]] on the console consist of a joystick, soft (safe) E-Stop button, mode switches, and (TBD) a hard E-Stop?. In addition, an API will be available for controlling everything via a laptop plugged into the router.

6x Leg Computer
===
4x PWM for valves
1x analog in for compliant link sensor (w/ 5v to 1.8v divider)
2x analog in for string pots
1x analog in for hip string pot (v2) - ???
TBD: 3 or 1 voltage sensor to eliminate need for 12v supply (v2)

UI
===
Joystick
E stop button for safe stop
TBD: maybe a kill-the-power E stop
Laptop / API

