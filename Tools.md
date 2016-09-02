# Tools Used on TWIN node

1. SSH (Secure Shell)

2. TMUX (Terminal Multiplexer)

3. WebIOPi

4. SMCP

5. Inotify-Tools


## SSH

__SSH(Secure Shell)__ is used for remote login into the TWINs. By default [__OpenSSH__](www.openssh.com) will be available on the Raspberry Pis.

In order to create a *Headless-SSH* entry (without entering password everytime on Login) on your Laptop follow [this Documentation](https://www.raspberrypi.org/documentation/remote-access/ssh/passwordless.md)

Once the key is generated everytime a new TWIN is setup and ready to be deployed the following command will give the user *headless login*

	ssh-copy-id pi@IPv6:LL:addr%wlan0

You will need to give the password once again, but upon next login, you wont require it.

SSH can also be used to to trigger commands without loging into the Pi individually

	ssh -l pi fe80::IPv6:LL:NODE%wlan0 'python myScript.py'

The output of `myScript.py` will also be printed on the terminal unless the user presses <kbd>CTRL</kbd>+<kbd>C</kbd>

__Note__: the `%wlan0` should always be used with the __IPv6__ address since without the interface the address will not be detected.


### SCP (Secure Copy)

__SCP__ is used to transfer files over the Ad-Hoc network to individual Pis. SCP is a part of [__OpenSSH__](www.openssh.com
) and no additional installations are required.

In order to a file to a Pi the following command can be used:

	scp myFile pi@[fe80::IPv6:LL:Addr%wlan0]: /path/to/folder/on/pi

The above mentioned path, and the IPv6 address in `[]` are essential for transfering files with LL addresses


## TMUX

[__TMUX__](https://tmux.github.io/) is a powerful tool to attach and detach important processes or scripts running on the TWIN. Log files are maintained on the TWIN if there have been some failures but if the user wants to check the functioning of a script which is running in detached or background mode than this tool provides a wide range of utility.

To install __tmux__ on Raspberry Pis:

	sudo apt-get install tmux

If `myScript.py` is a script which keeps running for a long time and if it needs to accessed by the user than the following command lines can be used to detach/attach the process:

* create a new session for your script

		$ tmux new-session -d -s nameOfMySession './myScript.py'

* to check the list of all running sessions

		$ tmux ls

* to attach to a certain session

		$ tmux attach -t nameOFSession

* once attached you can observe your process, in order to come out of the session use the following keys: <kbd>CTRL</kbd>+<kbd>B</kbd>+<kbd>D</kbd>

* in order to remove the session

		$ tmux kill-session -t nameOfSession

In order to have more automated TWIN nodes it is suggested to use create a new session for a __bash__ script and place it in the `crontab` file of the Pi. This automatically triggers the session on bootup. 

We use `tmux sessions` to trigger the `TWIN` code, activate the Parsing of incoming files, and uploading the respective data on __Z1__. The code can be found [Here](#)


## WebIOPi

## NOTE: Not working on Current configuration of Jessie

The initial prototype of the TWIN used static IPv4 Addresses and __HTTP__ based webpage to control GPIO pins. These pins were controlled using [__WebIOPi__](http://webiopi.trouch.com/).

The following steps sets up the WebIOPi on the Pi:

	$ wget http://sourceforge.net/projects/webiopi/files/WebIOPi-0.7.1.tar.gz
	$ tar xvzf WebIOPi-0.7.1.tar.gz

There have been some compatibility issues for Raspberry Pi-2 Model B and hence a patch is used in order to solve the compatibility issue. The patch is available at [PatchForWebIOPi](https://github.com/doublebind/raspi). Follow the steps to use the patch:
	
	$ cd WebIOPi-0.7.1/
	$ wget https://raw.githubusercontent.com/doublebind/raspi/master/webiopi-pi2bplus.patch
	$ patch -p1 -i webiopi-pi2bplus.patch
	$ sudo ./setup.sh

This should install the WebIOPi. Since the Upgrade to IPv6 we do not use the IPv4 addresses and HTTP based webpage but on the contrary we use [__CoAP__](www.coap.technology) which is light-weight __RESTful API__

In order to keep the standard __CoAP Port: 5683__ available go to `/etc/webiopi/config` and comment out all of the things related to __HTML__. This page will also help you decide which GPIO Pins would be used. In the end use:

	update rc-d webiopi defaults

## SMCP
The GPIO pins can be controlled using the __RESTful API__ of __CoAP__ through WebIOPi. In order to control these pins we use [__SMCP__](https://github.com/darconeous/smcp) as a command-line tool. There is a [Documentation](http://webiopi.trouch.com/RESTAPI.html) of __REST API__ for the WebIOPi which can be used for the manipulation of GPIO.

Example of getting information of the GPIO pins on the Pi via __SMCP__:

	$ smcpctl coap://[fe80::aabb:ccff:fedd:eeff%wlan0]
	Listening on port 61616.
	coap://[fe80::aabb:ccff:fedd:eeff%wlan0]> get  /GPIO/20/value
	1

This shows that the GPIO 20 is High or value is 1

Example of setting information of the GPIO pins on the Pi via __SMCP__:

	$ smcpctl coap://[fe80::aabb:ccff:fedd:eeff%wlan0]
	Listening on port 61616.
	coap://[fe80::aabb:ccff:fedd:eeff%wlan0]> post  /GPIO/20/value/1
	1

In order to get the status of all GPIO Pins:
	
	$ smcpctl coap://[fe80::aabb:ccff:fedd:eeff%wlan0]
	Listening on port 61616.
	coap://[fe80::aabb:ccff:fedd:eeff%wlan0]> get /GPIO/*

This will return the __JSON__ format of the complete GPIO pins status

## Inotify-Tools
[__Inotify-Tools__](https://github.com/rvoicilas/inotify-tools/wiki) is a tool used for monitoring changes in the filesystem. It is used on the TWIN particularly upload a file on to the __Zolertia-Z1__ when a new __.ihex(Intel HEX) file__ is placed inside a specified folder. We use this tool within a __bash__ script which furthermore triggers the __Z1-BootStrapLoader__ to upload the code on the sensor node. 

The Code Snippet is as follow:

	# /bin/bash

	burnProgram() {
		echo "++++ Erasing the Mote"
		cd /home/pi/contiki-2.7/tools/z1/
		./z1-bsl-nopic --z1 -c /dev/ttyUSB0 -e && sleep 2
		echo "++++ Programming the Mote"
		./z1-bsl-nopic --z1 -c /dev/ttyUSB0 -I -p main.ihex && sleep 2
		echo "++++ Resetting the Mote"
		./z1-bsl-nopic --z1 -c /dev/ttyUSB0 -r
		echo "MOTE Ready!"
	}

	inotifywait -m -r -e create --format '%f' /this/dir/ | while read NEWFILE

	do
		burnProgram
	done


The complete Code can be Found [Here](#)


	



