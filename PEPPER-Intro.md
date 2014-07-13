# Intro

The PEPPER board is a stepper driver board designed as add-on for the BeBoPr series of boards. It can be used instead of the on-board Pololu or StepStick modules and adds an extra (fifth) axis to the BeBoPr++. **With the new DECAMUX cable, two PEPPERs can connect to a single BeBopr, giving 10 axes to control**.

*For anyone wondering about the name: It comes from the project name "PEnta stePPER", and it adds some spice to your BeBoPr.*

## Features

- step, direction and enable [interface signals](PEPPER-Signals)
- [Texas Instruments' DRV8825](http://www.ti.com/product/drv8825) stepper drivers for 5 axes.
- per axis, [software configurable](PEPPER-Configuration) current limit setting up to 2.5 A in 0.1 A increments.
- per axis, [software configurable](PEPPER-Configuration) micro stepping up to 1:32.
- per axis, [software configurable](PEPPER-Configuration) current decay mode setting.
- fast [change of configurations](PEPPER-States) via hardware select lines.
- [flexible cooling](PEPPER-Keep-It-Cool) options depending on use.
- non-volatile configuration of stepper driver settings.
- attaches directly to the BeBoPr or via a single 16-wire ribbon cable (included).
- two connectors on the Z axis for parallel operation of two motors.
- three LEDs to show the (active) state of the drivers. 

## Supported software

- MachineKit (a fork of LinuxCNC, formerly EMC2)
- The BeBoPr 3D printer software (currently only 4 axes).

In fact, no special software is necessary to use the PEPPER to drive motors, but to [configure the board](PEPPER Configuration) with new settings, some software is needed. Both MachineKit and the BeBoPr software include that utility. This is all open source software and can be used as template for custom applications.

## Supported controllers

- BeBoPr++
- BeBoPr+
- BeBoPr with Bridge
- BeBoPr R3 by circuitco
- custom hardware that uses step/dir/ena signals as output
  
Some of the BeBoPr boards may require closing a solder bridge or jumper, see [here](PEPPER-Compatibility) for more information.

## Future developments

Some information on how to connect multiple PEPPERs to a single BeBoPr (e.g. to **more than 5 axes**) can be found [here](PEPPER-Future-Developments). See also the [announcement made here](https://groups.google.com/forum/#!topic/machinekit/0aYZ0jUaGkY).

## How to Buy
The PEPPER can be bought either as [kit](PEPPER-Availability#DIY-Kit) (without the though hole components mounted) or as completely [assembled board](PEPPER-Availability#Fully-Assembled). In both cases, the partially (SMD) assembled boards have been fully tested. [The prices](PEPPER-Pricing) for the kit and fully assembled board differ, the kit being slightly cheaper itself, and much cheaper to ship. Ordering can be done via the usual (BeBoPr) way: via email. See at the end of the [BeBoPr++ product page](http://elinux.org/BeBoPr++) at elinux.org for the email address.
