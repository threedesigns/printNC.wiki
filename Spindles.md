# Spindles
Spindles can be split into 2 categories.  
- Routers (typically used for woodworking)
- Air cooled and water cooled spindles

## Routers
These are the typical type of router used by hobbiests for home wood working.  
They usually have some sort of speed control and are generally considered powerful enough for wood work.

|Pros|Cons|
|:---|:---|
|Inexpensive|Noisy|
|Easily available|Poor Maximum life|
|Powerful enough for wood|Not designed for extended use (hours)|
||Low Precision|
||Low torque at low speeds|
||Poor speed control|

The speed control on the router can be addressed to allow more fine grained control using a [SuperPID](http://www.vhipe.com/product-private/SuperPID-Home.htm) but this is expensive.  

There are two brands which are usually chosen if going down this route.  
- Dewalt DWP611
- Makita RT0701C

## Air cooled spindles
These are available in many sizes but generally, only 4 sizes are considered for the home built CNC routers due to the power requirements.  
These are:
|Rating|Torque|Collet Size|110v Current|220v Current|
|:---|:---|:---|:---|:---|
|0.5kW|0.5Nm|ER11|4.5A|2.25A|
|0.8kW|0.3Nm|ER11/16|7.2A|3.6A|
|1.5kW|0.6Nm|ER11/16|13.6A|6.8A|
|2.2kW|0.875Nm|ER20|20A|10A|

In countries that use 110v, if 220v can be made available, this is a much better route to go down.

The collet size is important as it denotes the size of cutter that can be used on the machine.  
|Collet Size|Length|Diameter|
|:---|:---|:---|
|ER11|18 mm| 11.5 mm|
|ER16|27.5 mm|17 mm|
|ER20|31.5 mm|21 mm|

Pros and cons of spindles

|Pros|Cons|
|:---|:---|
|Run for longer|more expensive|
|Higher precision|water cooled require a pump|
|more power||

The water cooled spindles run a lot quieter than the air cooled spindles.  

### Air cooled and water cooled spindle controllers

Typically, the 0.5kW and 0.8kW spindles come with controllers that only allow for speed control by rotating a control knob. This makes juding the current speed difficult.  
As with the routers, controllers such as the [SuperPID](http://www.vhipe.com/product-private/SuperPID-Home.htm) can be employed but again, it would be worth while spending that money on a higher powered spindle.  

The 1.5kW and higher spindles have VFD (variable frequency drive) controllers. These allow for a lot more accurate speed control. They also allow for speed control through gcode. In some cases an adapter such as [this one](https://www.amazon.com/gp/product/B079B5MRQC) will be required to allow this.