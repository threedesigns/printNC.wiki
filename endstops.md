# Endstops

There are many different types of endstops that can be used on the printNC.  
They can be either contact (requiring two parts of the frame to touch) or non-contact.  
Unless repeated homing of the spindle during operation is required, the accuracy of the endstop is not critical.
Some examples are below

# Microswitch - Contact

A simple but very effective form of endstop. A recommended manufacturer is Omron.

It is recommended that you use the normally-closed contacts of the microswitches, which are generally the outside two connections on the microswitch. This is to prevent interferance, leading to false triggering of the endstops.

## Hall Sensors - Non-contact

These use magnets attached to the moving part of the frame to trigger a reed switch when nearby. These are available in both 3.3v and 5v.

## Optical Endstops

Use a "flag" attached to the moving part of the frame to break an infrared beam. These are available in both 3.3v and 5v.

## Inductive Sensors

These use a magnetic field to detect objects and will therefore only work with metal items. They come in both NPN and PNP.

## Capacitive Sensors

These use an electric field to detect objects and will work with both metal and non-metal items. They come in both NPN and PNP.