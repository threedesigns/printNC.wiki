# Stepper Motor Drivers

If using closed loop stepper drivers, these are typically supplied with the correct driver as a package. Therefore, this information is only applicable to the open loop stepper motors.

The stepper motor driver takes the movement command sent from the controller and applies the power to the stepper motor. In simple terms its switching on a higher voltage supply using a low voltage supply.  
The drivers are available in many different types and only a handful will be discussed here.

The type of controller chosen to drive the project will have an effect on the type of driver chosen.

## Onboard Stepper Drivers

If a controller is chosen that has permanent onboard drivers (such as the duet 2 wifi/ethernet), this will limit the maximum voltage that can be used to drive the stepper motors. Higher voltage equals more speed and a higher current will equal more torque. The current that can be supplied to the drivers will also be limited.

## Stepstick Type Stepper Drivers

These are the type of drivers used in the 3D printing world. As most 3D printers use Nema 17 sized motors, the voltage and current that they can supply is more than adequate but in a similar fashion to the onboard stepper drivers, these will ultimately limit the type of drivers that can be driven.

## External Stepper Drivers

This type of driver are the most suitable for the printNC. Some examples are listed below:
- TB6600 - This is the driver that is supplied in the AliExpress kit and is a good entry level driver. It can be used with up to 42v DC power supplies and can output up to 4A.
- DM542 - This is considered to be the next step up from the TB6600. It can be used with up to 50v DC power supplies and can output up to 4.2A. 
- DM566 - It can be used with up to 50v DC power supplies and can output up to 5.6A. 
- DM860H - It can be used with up to 80v DC power supplies and can output up to 7.2A. 