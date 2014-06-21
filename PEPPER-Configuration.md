
## Stepper Driver Configuration

### Software configuration
Instead of usual DIP switches (or jumpers) for the micro stepping and decay settings and a trimmer for the current limit, the PEPPER board allows these configuration settings to be made by software.

### Non-volatile
With the Pololu kind of modules, configuration was mainly fixed because it requires manual intervention to change a switch, jumper or trimmer setting. The PEPPER has on-board non-volatile storage to remember all settings. And after a power cycle it will operate with the settings that were used before.

### I/O Expander
A small MCU on the PEPPER board functions as I/O expander that generates the micro stepping, decay mode and current limit settings. For each axis, the analog current limit configuration is done in 32 steps of 100 mA each (5-bits). The current decay setting uses two bits to select one of the three states: mixed, fast and slow decay. The micro-step mode selection uses 3 bits to select one of the valid modes between 1:1 and 1:32 micro stepping. And one additional bit determines whether that axis can be active or that it is kept disabled.

### SPI Configuration
With the limited number of signals that connect the PEPPER to the BeBoPr, configuration of the PEPPER had to be done serially (SPI-like) and by giving some of the signals an alternate function for configuration.
The SPI configuration is one way only, reading back the configuration from the PEPPER is not implemented. During transfer and in the EEPROM, the configuration data is protected by a CRC checksum against accidental over writes and other faults.

The global IO_enable (active low) is used to enter configuration mode. During configuration the [two enable signals](PEPPER-Signals#J1---interface-connector) are used for serial clock and serial data.

### Four States
Since the PEPPER has four (five if you also count the disabled state) operational states, the configuration data for each axis can be programmed for each state separately.
 