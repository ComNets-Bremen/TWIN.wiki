## Operating-System for Raspberry Pis

We are using [__Raspbian Jessie 8.0__](https://www.raspberrypi.org/blog/raspbian-jessie-is-here/)

__Note__ : It is *highly recommended* to use a fresh install for __Jessie__ on SD-Cards. If you perform `dist-upgrade` from __Wheezy__ to __Jessie__, there will be a lot of *problems* in terms of
missing packages or misbehaviour on Pis!

Raspbian Jessie can be from [downloaded here](https://www.raspberrypi.org/downloads/raspbian/). Micro SD cards with __8GB__ or more is necessary. Follow [this tutorial](https://www.raspberrypi.org/documentation/installation/installing-images/README.md) to write an Image onto the micro SD Card.

### Setting Up the Pi

1. The initial boot will into the GUI Desktop, in order to change that open the terminal <kbd>CTRL</kbd>+<kbd>ALT</kbd>+<kbd>T</kbd>

2. Configure the Pi using `sudo raspi-config`

3. If not done previously, choose __Expand Filesystem__

4. Choose __Boot Options__ and select __B1 Console__ option to boot into the console every with a password entry

5. In the __Wait for Network at Boot__, select __NO__

6. In __Advanced Options__, change the name of the Pi to user preference

7. Enable __SSH__ in the __Advanced Options__

8. Finally exit the configuration and reboot the Pi

## Backchannel Setup

__TWIN nodes__ are independent from the *Infrastructure mode*. They do not require any Router nor an IPv4 Address.

We use the __IPv6 Link-Local Addressing Scheme__ here which have the `fe80::` value and are unique to each interface.

An example IPv6 Link-Local Address may look something like : `fe80::11aa:bbff:fecc:ddee` which is
derived from the __WLAN Hardware Address: 10:aa:bb:cc:dd:ee__



### Setup Steps
Note you must be superuser to perform below mentioned configurations. Use `sudo su` and proceed.

1. Firstly backup the original `/etc/network/interfaces` and then perform changes to the original file

        cp /etc/network/interfaces /etc/network/interfaces.backup
        
        nano /etc/network/interfaces

2. It is recommended to keep `dhcp` running on the `eth0` for any *off-air Firmware, System upgrades or NTP time synchronization* and use `wlan0` for Ad-Hoc
	

		## Content of /etc/network/interfaces File

		auto lo
		iface lo inet loopback

		## Ethernet LAN
		iface eth0 inet dhcp

		## WLAN AdHoc
		auto wlan0
		allow hot-plug wlan0
		iface wlan0 inet6 auto ## IPv6

	<kbd>CTRL</kbd>+<kbd>O</kbd>+ <kbd>Enter</kbd> and <kbd>CTRL</kbd>+<kbd>X</kbd>

3. IPv6 is enabled by default on __Jessie__. However the IPv6 Address generated will not be based on
__SLAAC__. To enable __SLAAC__ on the `wlan0` interface do the following:

		# nano /etc/dhcpcd.conf

		# Generate stable private IPv6 Address
		## Change from private to slaac
		slaac slaac
        # No DHCP on wlan0
        denyinterfaces wlan0

	<kbd>CTRL</kbd>+<kbd>O</kbd>+ <kbd>Enter</kbd> and <kbd>CTRL</kbd>+<kbd>X</kbd>

4. enable __SSH__ on the Pi by typing `raspi-config` and in __Advanced Options__ go to __SSH__ and enable it (For __Jessie__ it should already be configured)

5. you will need to configure your `wlan0` interface in Ad-Hoc mode with appropriate information about your Ad-Hoc network such as your 
__ESSID__ and __Channel__ number. This can done at Boot time


		nano /etc/rc.local

		########### Contents of rc.local file

		createAdHocNetwork()
		{
			echo "Creating AdHoc Network"
			echo "Setting Network Parameters"

			ifconfig wlan0 down
			iwconfig wlan0 channel 6 essid name-of-adhoc-network mode ad-hoc
			ifconfig wlan0 up
		}

		createAdHocNetwork

		exit 0

	<kbd>CTRL</kbd>+<kbd>O</kbd>, <kbd>Enter</kbd> and <kbd>CTRL</kbd>+<kbd>X</kbd>


6. Disabling IPv6 on `eth0` and `lo`. This maybe be requirement for the Main Socket program to overcome socket binding issues.

		nano /etc/sysctl.conf

		## at the end of File add these lines
		## to disable IPv6 on lo and eth0
		## no spaces on between Equal signs and values

		net.ipv6.conf.eth0.disable_ipv6=1
		net.ipv6.conf.lo.disable_ipv6=1

	<kbd>CTRL</kbd>+<kbd>O</kbd>, <kbd>Enter</kbd> and <kbd>CTRL</kbd>+<kbd>X</kbd>

7. Accessing the Pi's connectivity using __mDNS__ can be done by editing the `/etc/nsswitch.conf`

                nano /etc/nsswitch.conf

                ## change the hosts file

                hosts:    files mdns_minimal [NOTFOUND=return] dns mdns
   
    <kbd>CTRL</kbd>+<kbd>O</kbd>, <kbd>Enter</kbd> and <kbd>CTRL</kbd>+<kbd>X</kbd>

8. finally reboot your pi using the command `reboot`

Now, the pi would be available via `ping6 -I wlan0 pi_name.local`. You can reach the Pi via another TWIN Node or a computer on the same channel and ESSID.