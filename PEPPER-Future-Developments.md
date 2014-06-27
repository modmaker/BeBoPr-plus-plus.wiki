# PEPPER Future Developments

Here are some ideas about using multiple PEPPER boards to extend the number of axes controlled by a BeBoPr. 

## Daisy Chaining Multiple PEPPERs
Multiple PEPPERs could be connected to one BeBoPr via a daisy-chain. In that case all signals connect to all PEPPERs and the enable signals in combination with the programmed configurations can be used to activate any set of axes simultaneously.

The limitation of this situation is that only 5 different axes can be active at the same time. And it requires some awareness of the situation for the software.

### Imaginary 3D-printer configuration
Some large Mendel Prusa like 3D-printer has two separate Nema-23 motors, one for each Z axis. These need to run synchronously and normally could connect to one PEPPER. But because of the dimension and current needed, each of these motors requires a separate driver. So each motor is connected to the Z-axis output of one PEPPER.

If we would like to run the Z-axis motors individually each motor can be disabled in one of the four enable states while the other is kept enabled. This could be used for homing a gantry system: Normally both motors run synchronously, during homing, one of the motors can be turned off to make small corrections on the other axis. 

Now this imaginary 3D-printer uses two extruders. The first extruder is able to mix two filaments by driving the A and B axis simultaneously. The second extruder has four filaments and feeds one at a time. It uses the B axis to select one of these filaments and drives that filament with the A axis motor. The active extruder is selected via the enable states.


|PEPPER|axis|function|hold state|active states
|------|----|--------|:----:|:----------:|
|1|X|X-axis movements|0&1|2&3
|1|Y|Y-axis movements|0&1|2&3
|1|Z|Z-axis motor 1|0|1,2&3
|2|Z|Z-axis motor 2|0&1|2&3
|1|A|extruder 1 motor 1|0,1&3|2
|1|B|extruder 1 motor 2|0,1&3|2
|2|A|extruder 2 motor 1|0,1&2|3
|2|B|extruder 2 motor 2|0,1&2|3

So in state 0, the motors are programmed at a hold current, not to lose position. State 1 is used to correct the Z position offset between the two Z-axis motors. State 2 is used when extruder 1 is used, state 3 when extruder 2 is used. The printer can be homed in both state 2 and 3, state 1 is used to run only one of the Z axes.

## Running 10 (or more) Axes
Since MachineKit can control a vast amount of axes on a single BeBoPr&BeagleBone and multiple PEPPERs could connect to that BeBoPr, it should be possible to run 10, 15 or even 20 axes simultaneously. If we only could get the signals at the right place, at the right time. The answer could be: Multiplexing. The PRU on the BeagleBone should be fast enough to timeplex multiple banks of XYZAB step and dir signals onto the BeBoPr's outputs. A tiny de-multiplexing breakout board could then latch the signals for each bank and feed them to the proper PEPPER driver board.

Currently there's a small DECAMUX prototype board for two PEPPERs running at OSH park. The PEPPER boards just arrived from production. So in due time this configuration can be tested. There's still work on the PRU software to be done. The current code could be changed to do the multiplexing, or the second PRU could be used to handle this multiplexing task.
