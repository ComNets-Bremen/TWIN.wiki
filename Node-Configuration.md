## Configuration File

With every `.tar` file sent, there should be an `config.ini` file. This file will include
*two* major parameters:

* `file` : to specify which `.ihex` file needs to be uploaded on the __Z1__ connected to the specific node.

* `time` : to specify when will the TWIN node send back the collected logs to the nearest (heard) Fountain.

* `DATA` : controls the GPIO pin 20 acc. to BCM layout to take care of the Data Line of the Isolation Board

* `POWER` : controls the GPIO pin 21 acc. to BCM layout to take care of Isolation between the sensor node and USB power supply

A typical `.tar` looks like this:

	|=> Data.tar
		|=> config.ini
		|=> file1.ihex
		|=> file2.ihex

It can be made using :

	tar cvf Data.tar config.ini file1.ihex file2.ihex


A typical `config.ini` file looks like this and can be created using a standard Text Editor:

	[node1]
	file = file1.ihex
	time = 13:25
    DATA = 0
    POWER = 1

	[node2]
	file = file2.ihex
	time = 14:00
    DATA = 1
    POWER = 0

	[node3]
	file = file1.ihex
	time = 14:15
    DATA = 0
    POWER = 0

	[node4]
	file = file1.ihex
	time = 14:30
    DATA = 1
    POWER = 1
	..

`file1.ihex` and/or `file2.ihex` can be generated using any of the Standard Operating Systems like __Contiki-OS__ or __RIOT-OS__ et.al.



