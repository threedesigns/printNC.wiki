# Power Supplies

These need to be chosen in tandem with the [stepper motors](https://github.com/threedesigns/printNC/wiki/steppers) and [stepper motor drivers](https://github.com/threedesigns/printNC/wiki/stepperdrivers).  
The amount of current that is going to be required to power all of the stepper motors needs to be calculated to ensure that the power supply is able to supply what is required. It is also worth adding an additional axis and some overhead to allow the machine to be expanded further down the line without the need to replace the power supply.  
The power supply should also be able to supply close to the upper voltage of the stepper motor drivers that are chosen. If for example the stepper motor driver chosen is the TB6600, which has a maximum voltage of 42v, a power supply of 36v would be chosen. If the driver is rated for a maximum of 50v, a power supply of 42v would be chosen. This would result in the driver working at around 80%-85% capacity.

Also be aware that the controller used will probably require a different input voltage (5v for example), in which case, the appropriate power supply will also have to be sourced.

## Recommended Manufacturer

If the go to manufacturer for power supplies is MeanWell. They are known to supply good, reliable power supplies. Due to the amount of current that is required, it may well be found that more than one power supply is required to allow the necessary current to be produced.

Another route to go down is to find a server power supply.
The current recommended power supply is a Cisco WS-CAC-6000W or similar output in the series. These are able to supply up to 127A @42v (as well as 3.3v, 5v and 12v) and can usually be bought refurbished very cheaply. The voltage can be lowered or increased. Further information can be found [here](https://forum.mosfetkiller.de/viewtopic.php?f=2&t=63559).

A method for connecting the CISCO WS-CAC-1300W Catalyst 6500 power supply is here:  