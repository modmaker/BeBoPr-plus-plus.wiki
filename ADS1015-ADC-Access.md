> **2014-04-12** Initial release. Please send comments to wiki@aeselectronics.nl

# Using the ADS1015 A/D converter on the BeBoPr

The I2C ADC that can be found on the BeBoPr++ and that may be [retro-fitted](https://github.com/modmaker/BeBoPr/wiki/Better-Analog-Inputs) to the earlier BeBoPr boards, allows accessed in a variety of ways. Two of these are shown here.

### ADC access without dedicated driver

For an occasional reading of the ADC, no driver is needed. The following shell script uses the *i2ctools* and 'raw' access to configure and read the ADC:

	#!/bin/sh
	for i in 4 5 6 ; do
	        case "$i" in
	        "4") CFG="0x00c5" ;;
	        "5") CFG="0x00d5" ;;
	        "6") CFG="0x00e5" ;;
	        esac
	        i2cset -y 1 0x48 1 $CFG w
	        RES=`i2cget -y 1 0x48 1 w`
	        until [ "$RES" = "$CFG" ] ; do
	                RES=`i2cget -y 1 0x48 1 w`
	        done
	        X=`i2cget -y 1 0x48 0 w`
	        XX="0x0`echo $X | cut -c 5-6``echo $X | cut -c 3`"
	        printf "AIN$i = %d mV\n" $XX
	done
	exit

Running this code shows the voltages at the three ADC inputs:

	linuxcnc@arm:~/work$ sudo ./script_from_above.sh
	AIN4 = 1579 mV
	AIN5 = 1578 mV
	AIN6 = 1578 mV
	linuxcnc@arm:~/work$

### ADC access via ADS1015 driver

If the driver is installed, getting the results is as simple as reading a file from the *sysfs* tree. Instructions on how to install the driver can be found at ["ADS1015 Driver Installation"](https://github.com/modmaker/BeBoPr-plus-plus/wiki/ADS1015-Driver-Installation)

	#!/bin/sh
	for ch in 4 5 6 ; do
	    printf "Channel #%s: %4s mV\n" $ch `cat /sys/bus/i2c/drivers/ads1015/1-0048/in${ch}_input`
	done
Running this (*ads1015.sh*) scripts gives the following results:

	linuxcnc@arm:~/work$ ./ads1015.sh
	Channel #4: 1578 mV
	Channel #5: 1578 mV
	Channel #6: 1578 mV
	linuxcnc@arm:~/work$

### Scale
The methods above show the raw ADS1015 input voltages in milli-Volt. This roughly half the input voltage on the connectors pins. So a reading of 1600 mV would indicate an input voltage of 3.20 Volts on the connector. The programmable gain amplifier of the ADS1015 is set to +/- 2.048 Volt input range, as only the positive input range is used, this gives exactly 1 mV resolution.

For more details on the converter and input scaling, download the [**BeBoPr++ User Manual**](https://github.com/modmaker/BeBoPr-plus-plus/blob/master/BeBoPr++%20User%20Manual.pdf?raw=true) and the [**ADS1015 datasheet**](http://www.ti.com/cn/lit/gpn/ads1015).
