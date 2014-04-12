> **2014-04-12** Initial release. Please send comments to wiki@aeselectronics.nl

This page describes how to configure Linux on your BeagleBone so that the serial ADC on the BeBoPr can be used for more accurate sensor readings.

### 1. Check for presence of the driver

To determine whether the ads1015 river is present in the kernel of the running system, examine the kernel configuration of the running kernel:

	root@bbb:~# zcat /proc/config.gz |  grep ADS1015
	# CONFIG_SENSORS_ADS1015 is not set
	root@bbb:~#

The output above shows that the driver is missing and another kernel is needed. In that case (e.g. with a stock Angstrom or Debian distribution kernel), there's no simple solution.

On the other hand, if the output is as in one of the examples shown below, luck is on our side.

	linuxcnc@arm:~$ zcat /proc/config.gz | grep ADS1015
	CONFIG_SENSORS_ADS1015=m
	linuxcnc@arm:~$
>>>	

	linuxcnc@arm:~$ zcat /proc/config.gz | grep ADS1015
	CONFIG_SENSORS_ADS1015=y
	linuxcnc@arm:~$

In the first situation (an example taken from MachineKit), the output shows that the ADS1015 driver is built as a loadable kernel module and probably present on the system. The second example shows that the driver is a fixed part of the kernel. Then there's no need to load a module and step 2 can be skipped.

### 2. Locate and load the driver module.

If the driver is compiled as a loadable kernel module, it probably exists in the file-system. A quick scan shows this to be true:

	linuxcnc@arm:~$ find /lib/modules/ -name ads1015.ko
	/lib/modules/3.8.13xenomai-bone33/kernel/drivers/hwmon/ads1015.ko
	linuxcnc@arm:~$

When the driver is not present, a new one should be build or retrieved from a system that runs the same kernel but has the loadable module installed. Building the driver module from sources is rather complex and goes beyond the scope of this page, search the internet for instructions.

Use *modprobe* to load the module:

	linuxcnc@arm:~$ sudo modprobe -v ads1015
	insmod /lib/modules/3.8.13xenomai-bone33/kernel/drivers/hwmon/ads1015.ko
	linuxcnc@arm:~$

Now *lsmod* will show that the driver is loaded: 

	linuxcnc@arm:~$ lsmod
	Module                  Size  Used by
	ads1015                 3548  0
	g_multi                56889  0
	libcomposite           17165  1 g_multi
	nfsd                  234233  2
	pwm_test                4120  0
	uio_pruss               4308  0
	linuxcnc@arm:~$

### 3. Load the device tree overlay

Since kernel version 3.8 (the version used on the BeagleBone Black), loading the module only is not enough. Some additional configuration and initialization is needed. This is done by loading a device tree overlay (a *.dtbo* file).

First check whether such a file is already present on the BeagleBone:

	linuxcnc@arm:~$ ls /lib/firmware/ads1015*
	/lib/firmware/ads1015-A0.dtbo
	linuxcnc@arm:~$

The output above shows that the file exists, otherwise [create the overlay from scratch](https://github.com/modmaker/BeBoPr-plus-plus/wiki/ADS1015-device-tree-overlay).

Now the cape manager can be used to load the overlay, but first have a look at the configuration before loading the overlay:

	linuxcnc@arm:~$ cat /sys/devices/bone_capemgr.*/slots
	 0: 54:P---L BeBoPr (3D-printer/CNC) Cape,R2,www.bebopr.info,cape-bebopr-brdg
	 1: 55:PF---
	 2: 56:PF---
	 3: 57:PF---
	 4: ff:P-O-- Bone-LT-eMMC-2G,00A0,Texas Instrument,BB-BONE-EMMC-2G
	 5: ff:P-O-- Bone-Black-HDMI,00A0,Texas Instrument,BB-BONELT-HDMI
	 6: ff:P-O-L Bone-Black-HDMIN,00A0,Texas Instrument,BB-BONELT-HDMIN
	linuxcnc@arm:~/adc$

This shows that the BeBoPr overlay named *cape-bebopr-brdg* has already been loaded.
To load the overlay for the ADS1015, use the following commands:

	linuxcnc@arm:~$ sudo -s
	root@arm:/home/linuxcnc# echo ads1015:A0 >/sys/devices/bone_capemgr.*/slots
	[ 2833.195103] bone-capemgr bone_capemgr.9: part_number 'ads1015', version 'A0'
	[ 2833.203660] bone-capemgr bone_capemgr.9: slot #7: generic override
	[ 2833.210272] bone-capemgr bone_capemgr.9: bone: Using override eeprom data at slot 7
	[ 2833.218342] bone-capemgr bone_capemgr.9: slot #7: 'Override Board Name,A0,Override Manuf,ads1015'
	[ 2833.228049] bone-capemgr bone_capemgr.9: slot #7: Requesting part number/version based 'ads1015-A0.dtbo
	[ 2833.237963] bone-capemgr bone_capemgr.9: slot #7: Requesting firmware 'ads1015-A0.dtbo' for board-name 'Override Board Name', version 'A0'
	[ 2833.253790] bone-capemgr bone_capemgr.9: slot #7: dtbo 'ads1015-A0.dtbo' loaded; converting to live tree
	[ 2833.268932] bone-capemgr bone_capemgr.9: slot #7: #1 overlays
	[ 2833.302852] bone-capemgr bone_capemgr.9: slot #7: Applied #1 overlays.
	root@arm:/home/linuxcnc# exit
	linuxcnc@arm:~$

Note the change when the overlay is loaded:

	linuxcnc@arm:~$ cat /sys/devices/bone_capemgr.*/slots
	 0: 54:P---L BeBoPr (3D-printer/CNC) Cape,R2,www.bebopr.info,cape-bebopr-brdg
	 1: 55:PF---
	 2: 56:PF---
	 3: 57:PF---
	 4: ff:P-O-- Bone-LT-eMMC-2G,00A0,Texas Instrument,BB-BONE-EMMC-2G
	 5: ff:P-O-- Bone-Black-HDMI,00A0,Texas Instrument,BB-BONELT-HDMI
	 6: ff:P-O-L Bone-Black-HDMIN,00A0,Texas Instrument,BB-BONELT-HDMIN
	 7: ff:P-O-L Override Board Name,A0,Override Manuf,ads1015
	linuxcnc@arm:~$ 

### 4. Test the ADC

To prevent confusion, the channel numbers in the driver were kept identical to those used on by the on-board (TSCADC) converter: 4, 5 and 6. [See here](https://github.com/modmaker/BeBoPr-plus-plus/wiki/ADS1015-ADC-Access) for instructions on how to test the ADC.

-----
