## ON/OFF Circuit.

The On/Off switch, it sounds very simple, it is just a switch. But is it really? From a safety perspective, a mechanical switch is usually not the best alternative on any machine that can move by itself.


## Emergency Stop

A Emergency Stop is a safety mechanism used to shut off machinery in an emergency, when it cannot be shut down in the usual manner. Unlike a normal shut-down switch or shut-down procedure, which shuts down all systems in order and turns off the machine without damage, a emergency switch is designed and configured to abort the operation as quickly as possible, and to be operated simply and quickly (so that even a panicked operator or a by-stander can activate it).

A emergency stop should **never be dependent on your control software working properly**. It is a good idea to also trigger a e-stop in your controller simultaneously, but this can not be the only method to achieve safety. You can have a large array of faults, and physically disconnecting power also removes danger from most electrical faults as well.

**The requirements for the emergency stop function as stipulated in IEC 60204-1 ("Safety of machinery") are as follows:**
* The emergency stop function must have priority over and deactivate all other functions and operation in any mode.
* The power supply for all machines that are capable of inducing a dangerous condition must be removed as quickly as possible without causing any other dangers.
* The reset function must not restart the stopped machine.

**There is also a requirement for the placement of the E-Stop buttons:**
* Emergency stop equipment must be located at each operator control station and at other locations where the initiation of an emergency stop can be required.
* Emergency stop equipment must be placed where operators can see and access them easily and can operate them without exposure to hazards.

### Rule of thumb about E-Stop button placement
These rules about placement can be cooked down to a rule of thumb called **"Within arms reach"**. Imagine yourself getting stuck point around the machine. Can you reach the emergency stop? If not, you might want to look into a secondary emergency stop button. At the same time, you want to avoid to place E-Stop buttons where they might interfere with the regular operation of the machine, so in the case of the PNC, the width of the working area and the 