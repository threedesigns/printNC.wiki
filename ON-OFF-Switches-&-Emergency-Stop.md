## ON/OFF Circuit.

The On/Off switch. It sounds very simple, it is just a switch. But is it really? From a safety perspective, a mechanical switch is usually not the best alternative on any machine that can move by itself. This is because it does not fulfill one of the basic safety conditions, that a machine never should be able to start unexpectedly and cause a dangerous situation after a cable is plugged in, a power loss is restored etc.

**In the standards document IEC 60204-1 ("Safety of machinery") we can read:**

* Upon restoration of the voltage or upon switching on the incoming supply, automatic or unexpected restarting of the machine shall be prevented where such a restart can cause a hazardous situation. 

**Self holding relay circuit**

The easiest way to implement a safe On/Off switch in our relatively simple machines is to make use of a self holding relay circuit, where you use momentary push buttons to turn the machine on and off and the relay is what saves the state. This kind of circuit is only stable with power on, so if you get a power loss of any kind, the machine will revert back to its "off" state, requiring the active decision to press "on" for the machine to be energized.

## Emergency Stop

An Emergency Stop is a safety mechanism used to shut off machinery in an emergency. Unlike a normal shut-down switch or shut-down procedure, which shuts down all systems in order and turns off the machine without damage, an Emergency Stop is designed and configured to abort the operation as quickly as possible, and to be operated simply and quickly (so that even a panicked operator or a by-stander can activate it).

An Emergency Stop should **never be dependent on your control software working properly**. It is a good idea to also trigger a e-stop in your controller simultaneously, but this can not be the only method to achieve safety. You can have a large array of faults, and physically disconnecting power also removes danger from most electrical faults as well.

**The requirements for the emergency stop function as stipulated in IEC 60204-1 ("Safety of machinery") are as follows:**
* The emergency stop function must have priority over and deactivate all other functions and operation in any mode.
* The power supply for all machines that are capable of inducing a dangerous condition must be removed as quickly as possible without causing any other dangers.
* The reset function must not restart the stopped machine.

**There is also a requirement for the placement of the E-Stop buttons:**
* Emergency stop equipment must be located at each operator control station and at other locations where the initiation of an emergency stop can be required.
* Emergency stop equipment must be placed where operators can see and access them easily and can operate them without exposure to hazards.

### Rule of thumb about E-Stop button placement
These rules about placement can be cooked down to a rule of thumb called **"Within arms reach"**. Imagine yourself getting stuck point around the machine. Can you reach the emergency stop? If not, you might want to look into a secondary emergency stop button. At the same time, you want to avoid to place E-Stop buttons where they might interfere with the regular operation of the machine, so in the case of the PNC, the width of the working area and the 