
# All PEPPER Module Signals

The following tables show all the connectors with associated signals. If in doubt about the pin numbering: All connectors have a square pad on the PCB for the first pin (pin nr 1).

The board has nine connectors, the most important ones are:
[J1 for the interface to the BeBoPr](#J1---interface-connector)
[J3 for stepper motor power](#J3---power-connector)
[J4 up to J9 for the stepper motors](#J456789)

### J1 - interface connector

The table below gives an overview of the signals on the 16 pin header connector. Numbering for this connector is as usual for header connectors: One even row and one odd row of pin numbers.

|pin nr|direction|signal name|comment|
|:----:|:-------:|:----------|:------|
|1|-|GND|logic ground
|2|-|VCC|+5 Volt supply from BeBoPr
|3|IN|#IO_ENABLE|active low, 10k pull-up to 3V3
|4|IN|B_DIR|DRV8825 DIR input for B axis
|5|IN|B_STP|DRV8825 STP input for B axis
|6|IN|A_DIR|DRV8825 DIR input for A axis
|7|IN|A_STP|DRV8825 STP input for A axis
|8|IN|Z_DIR|DRV8825 DIR input for Z axis
|9|IN|Z_STP|DRV8825 STP input for Z axis
|10|IN|Y_DIR|DRV8825 DIR input for Y axis
|11|IN|Y_STP|DRV8825 STP input for Y axis
|12|IN|X_DIR|DRV8825 DIR input for X axis
|13|IN|X_STP|DRV8825 STP input for X axis
|14|IN|#ENA2|active low
|15|IN|#ENA1|active low
|16|OUT|spare|do not connect!

The 5 Volts from pin #2 is used to generate 3.3 Volts for the on-board logic.
All inputs are 3.3 Volt TTL level compatible and also 5 Volt tolerant. So both 3.3 Volt and 5 Volt logic can be used to control the PEPPER.
Pin #16 connects to a 3.3 Volt level output signal from the on-board I/O expander.

### J2 - PDI programming header

This connector is used during manufacturing to program the firmware. If necessary it can be used to upgrade the firmware with an Atmel JTAGICE3 programmer.

|pin nr|signal name|comment|
|:----:|:----------|:------|
|1|PDI|
|2|VDD|device power (3V3)|
|3|-|not connected|
|4|-|not connected|
|5|#RST/PDI||
|6|GND|logic ground

<a name="J3"></a>
### J3 - power connector

This connector supplies the stepper motor power.

|pin nr|signal name|comment|
|:----:|:----------|:------|
|1|negative (-)|motor power|
|2|positive (+)|motor power|

<a name="J456789"></a>
### J4 - X axis stepper motor

|pin nr|signal name|comment|
|:----:|:----------|:------|
|1|A1|first coil, positive terminal
|2|A2|first coil, negative terminal
|3|B2|second coil, negative terminal
|4|B1|second coil, positive terminal

### J5 - Y axis stepper motor

|pin nr|signal name|comment|
|:----:|:----------|:------|
|1|A1|first coil, positive terminal
|2|A2|first coil, negative terminal
|3|B2|second coil, negative terminal
|4|B1|second coil, positive terminal

### J6 & J7 - Z axis stepper motors

These two connectors are connected in parallel for systems that require two motors to be driven at the same time for this axis. Use this feature only for identical motors and note that the stepper current will be distributed over the two motors

|pin nr|signal name|comment|
|:----:|:----------|:------|
|1|A1|first coil, positive terminal
|2|A2|first coil, negative terminal
|3|B2|second coil, negative terminal
|4|B1|second coil, positive terminal

### J8 - A axis stepper motor

|pin nr|signal name|comment|
|:----:|:----------|:------|
|1|A1|first coil, positive terminal
|2|A2|first coil, negative terminal
|3|B2|second coil, negative terminal
|4|B1|second coil, positive terminal

### J9 - B axis stepper motor

|pin nr|signal name|comment|
|:----:|:----------|:------|
|1|A1|first coil, positive terminal
|2|A2|first coil, negative terminal
|3|B2|second coil, negative terminal
|4|B1|second coil, positive terminal

