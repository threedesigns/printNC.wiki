# Power Supplies

These need to be chosen in tandem with the [stepper motors](https://github.com/threedesigns/printNC/wiki/steppers) and [stepper motor drivers](https://github.com/threedesigns/printNC/wiki/stepperdrivers).  
The amount of current that is going to be required to power all of the stepper motors needs to be calculated to ensure that the power supply is able to supply what is required. It is also worth adding an additional axis and some overhead to allow the machine to be expanded further down the line without the need to replace the power supply.  
The power supply should also be able to supply close to the upper voltage of the stepper motor drivers that are chosen. If for example the stepper motor driver chosen is the TB6600, which has a maximum voltage of 42v, a power supply of 36v would be chosen. If the driver is rated for a maximum of 50v, a power supply of 42v would be chosen. This would result in the driver working at around 80%-85% capacity.

Also be aware that the controller used will probably require a different input voltage (5v for example), in which case, the appropriate power supply will also have to be sourced.

## Recommended Manufacturer

If the go to manufacturer for power supplies is MeanWell. They are known to supply good, reliable power supplies. Due to the amount of current that is required, it may well be found that more than one power supply is required to allow the necessary current to be produced.

Another route to go down is to find a server power supply.
The current recommended power supply is a Cisco WS-CAC-6000W or similar output in the series. These are able to supply up to 127A @42v (as well as 3.3v, 5v and 12v) and can usually be bought refurbished very cheaply. The voltage can be lowered or increased. Further information can be found [here](https://forum.mosfetkiller.de/viewtopic.php?f=2&t=63559).

## Cisco Connection Method

A method for connecting the Sony CISCO WS-CAC-1300W Catalyst 6500 power supply is as follows:  

Materials needed: 
 - ring-style crimp stakon connectors 
 - 1m/3ft each of Red and Black #10 or #12 stranded single conductor wire
 - 1 - 6 pin PCIe power cable splitter
 - 1 or 2 - 6 pin PCIe power cable extension

Turn the power supply upside down and remove the front cover (16 small screws, leave the 4 in for the fan) and disconnect the 3 cables (fan, LEDs and line voltage)

Disconnect the two small cables running from the top to bottom circuit board. Then flip it over, removed the 6 screws on top, and two on the sides and stand up the top for access to the rear board with the power connections.

Remove the 4 screws to free the power connector board, and connect the PCIe 6 pin power splitter cable and #10 or 12 stranded with ring stakon crimped connectors to the 42V and 42GND screws.

Run the 6pin connector and two #10/12 wires though the hole in the back plate and reassemble.

Ensure all the connectors are attached before putting all the screws in. The 6 pin splitter for the back board, the two cables between the top and bottom circuit boards, and the three cables between the front plate and the top circuit board.

