# System Controller

Main controller will be BeagleBone Green (wireless w/wifi and BT) single board computer

## Important caveats re expansion headers:
* All digital expansion header pins are 3.3V (pins are NOT 5V tolerant so 5V servo serial lines must be level-shifted)
* Must not apply external voltage to expansion header pins until 3.3V line comes up. Using level-shifters on servo serial lines should provide this protection.

## Power supplies and wiring:
* Stepper motor drivers can be supplied by 12 to 24 VDC supply, high current.
* Servos should be supplied by separate, dedicated 7.5 VDC supply (anything up to 10V should be OK. Wall-wart might work).
* Negative side of these supplies should each be wired all the way to the drivers/servos. Do not share ground wires with digital signals.
* Not sure if stepper supply should be tied to digital ground at one point, or left floating.
* Servo supply does have tie to digital ground internal to the servo. Do not add any other tie-in.
* Gripper has separate grounds for servo power and microcontroller. Might connect these with a ferrite inductor inside the gripper?  

