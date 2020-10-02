## Required wiring for spindles:

Double-shielded (braided and foil) 4 conductor VFD wire. Shield and ground needs to be terminated to both VFD and spindle.

* 2.2kW 120V spindle use #16 AWG or 1.5mm^2 VFD cable.
* 2.2kW 220V spindle use #18 AWG or 1.0mm^2 VFD cable.
* 1.5kW 120V spindle use #16 AWG or 1.0mm^2 VFD cable.
* 1.5kW 220V spindle use #18 AWG or 0.75mm^2 VFD cable.
 

HP is typically used as the method of determining motor strength and required cabling. 
Metric and British horsepower are slightly different, so I'm going to use the median of 740W = 1HP. 
A 2.2kW spindle is a 3HP motor, and a 1.5kW spindle is a 2HP motor.  

Reference for calculations: https://www.lapptannehill.com/resources/technical-information/vfd-cable-selection-guide  
Reference for shield requirement:
https://www.wireandcabletips.com/how-much-importance-does-shielding-have-on-my-vfd-cable-selection/

## Recommended wiring for steppers:
Shield connected to ground at electronics enclosure only.

Foil shielded 4 conductor wire. 
Up to 5A steppers can use #22 AWG or 0.75mm^2 cable.

## Recommended wiring for endstop switches or sensors:

Cat5/6 ethernet cable (stranded or patch, not solid core or riser) or 2-3 conductor shielded #24AWG (or larger) 

## Recommended lengths for cable

For a standard sized PNC with the controller mounted within 1m of the end of the Y cablechain: 

* 5m (16.5ft) VFD cable
* 15m (50ft) Stepper cable
* 15m (50ft) endstop cable
