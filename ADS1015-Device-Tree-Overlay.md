> **2014-04-12** Initial release. Please send comments to wiki@aeselectronics.nl

### Building the ADS1015 device tree overlay

Create a text file with the following content:

	/*
	 * Copyright (C) 2013-2014 Bas Laarhoven
	 *
	 * This program is free software; you can redistribute it and/or modify
	 * it under the terms of the GNU General Public License version 2 as
	 * published by the Free Software Foundation.
	 *
	 * version 1.1 - 2014-03-23 cleanup for release
	 */
	/dts-v1/;
	/plugin/;
	
	/ {
	    compatible = "aes,bebopr", "ti,beaglebone", "ti,beaglebone-black";
	    /* identification */
	    part-number = "ads1015";
	    version = "A0";
		/* ----------- ADS1015 ------------ */
		// reserve resources for exclusive use: not needed
		// set pinmux: not needed
		// attach driver
		fragment@007 {
		    target = <&i2c2>;
		    __overlay__ {
				// needed to avoid gripping by DTC
				#address-cells = <1>;
				#size-cells = <0>;
				status = "okay";        // probably already set
				ads1015: ads1015@48 {
				    compatible = "ti,ads1015";
				    status = "okay";
				    #address-cells = <1>;
				    #size-cells = <0>;
				    reg = <0x48>;
				    channel@1 {
						reg = <4>;
						ti,gain = <2>;
						ti,datarate = <2>;
				    };
				    channel@2 {
						reg = <5>;
						ti,gain = <2>;
						ti,datarate = <2>;
				    };
				    channel@3 {
						reg = <6>;
						ti,gain = <2>;
						ti,datarate = <2>;
				    };
				};
		    };
		};
	};
	
Save this file as *ads1015-A0.dts*, the device tree source file. In the example below it was saved in *~/work*.

The next step is to compile it with the device tree compiler *dtc* and check the results:

	linuxcnc@arm:~/work$ dtc -O dtb -o ads1015-A0.dtbo -b 0 -@ ads1015-A0.dts
	linuxcnc@arm:~/work$ ls -la
	total 24
	drwxr-xr-x 2 linuxcnc linuxcnc 4096 Mar 24 11:22 .
	drwxr-xr-x 8 linuxcnc linuxcnc 4096 Mar 24 09:20 ..
	-rw-r--r-- 1 linuxcnc linuxcnc  879 Mar 24 11:22 ads1015-A0.dtbo
	-rw-r--r-- 1 linuxcnc linuxcnc 1553 Mar 24 11:22 ads1015-A0.dts
	linuxcnc@arm:~/work$

If the compilation fails, *dtc* may be missing or it's too old. An up-to-date version of the device tree compiler is needed. Old versions will not recognize the '*-@*' option. Search the internet for help.

Store the file in */lib/firmware*, the location where the cape manager expects to find it.

	linuxcnc@arm:~/work$ sudo cp ads1015-A0.dtbo /lib/firmware/
	linuxcnc@arm:~/work$ ls -l /lib/firmware/ads1015-A0.dtbo
	-rw-r--r-- 1 root root 879 Mar 24 11:30 /lib/firmware/ads1015-A0.dtbo
	linuxcnc@arm:~/work$

The ADS1015 device tree overlay is now ready for use.
