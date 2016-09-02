## Quick Setup

### Firmware for Raspberry Pi-2

We are using [__Raspbian Jessie 8.0__](https://www.raspberrypi.org/blog/raspbian-jessie-is-here/)

__Note__ : It is *highly recommended* to use a fresh install for __Jessie__ on SD-Cards. If you perform `dist-upgrade` from __Wheezy__ to __Jessie__, there will be a lot of *problems* in terms of
missing packages or misbehaviour on Pis!
		
		cat /etc/os-release

		PRETTY_NAME="Raspbian GNU/Linux 8 (jessie)"
		NAME="Raspbian GNU/Linux"
		VERSION_ID="8"
		VERSION="8 (jessie)"
		ID=raspbian
		ID_LIKE=debian
		HOME_URL="http://www.raspbian.org/"
		SUPPORT_URL="http://www.raspbian.org/RaspbianForums"
		BUG_REPORT_URL="http://www.raspbian.org/RaspbianBugs"

### Network Setup

__TWIN nodes__ are independent from the *Infrastructure mode*. They do not require any Router nor an IPv4 Address.

We use the __IPv6 Link-Local Addressing Scheme__ here which have the `fe80::` value and are unique to each interface.

An example IPv6 Link-Local Address may look something like : `fe80::11aa:bbff:fecc:ddee` which is
derived from the __WLAN Hardware Address: 10:aa:bb:cc:dd:ee__



## Setup Steps
Note you must be __root__ to perform below mentioned configurations. Use `sudo su` and proceed.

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

7. finally reboot your pi using the command `reboot`



Once the Pi has been rebooted use another Pi or a Laptop which has been configured to the same Ad-Hoc Mode to check the Connectivity. Or you can login to the Pi
and check the connectivity accordingly using the `ifconfig wlan0` command

	$ ifconfig wlan0
	wlan0 Link encap:Ethernet  HWaddr 10:aa:bb:cc:dd:ee  <===== Your MAC Address
          inet6 addr: fe80::11aa:bbff:fecc:ddee/64 Scope:Link  <==== Your Link-Layer Address is up
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1


__Note__: If you use another Ad-Hoc device, remember that your Device's (Pi/Laptop) `wlan0` should also have the same `essid` and `channel` values with a similar configuration of IPv6 as mentioned above. 

You can check the Network Connectivity using `ping6`

	ping6 -I wlan0 fe80::11aa:bbff:fecc:ddee

you should be able to ping your Pi without an IPv4 Address nor any __DHCP__ Configuration!

__Note__: Mentioning the interface using `-I wlan0` is important.

### Reaching Pis Using Names

IPv6 Link-Local Addresses are long and tedious to remember, hence reaching your Pi with an appropriate name would make things easier!

We can rename our Pi and use this name with `ping6` instead of the `fe80::` address

1. on your Pi (as __root__):

		nano /etc/hosts
		
	the file will show the following content:

		127.0.0.1       localhost
		::1             localhost ip6-localhost ip6-loopback
		fe00::0         ip6-localnet
		ff00::0         ip6-mcastprefix
		ff02::1         ip6-allnodes
		ff02::2         ip6-allrouters

		127.0.1.1      	raspberrypi
	
	change the name at next to the address `127.0.1.1` to something you want the Pi to be called. Be Creative! For instance:

	`127.0.1.1		millenialfalcon`

	<kbd>CTRL</kbd>+<kbd>O</kbd>, <kbd>Enter</kbd> and <kbd>CTRL</kbd>+<kbd>X</kbd>

2. use the same name to change the content of the file at `/etc/hostname`:

	
		echo 'millenialfalcon' > /etc/hostname

		cat /etc/hostname # should give you the changed name
		
		millenialfalcon

3. commit the changes using the following:

		/etc/init.d/hostname.sh

4. You can access your Pi using the mDNS suite called __Avahi-Daemon__ which uses the `.local` suffix to identify nodes using the mDNS Query. (available on __Jessie__ by default)


5. finally reboot your Pi and you should be reachable to it via the name you have given along with `ping6` : 

		ping6 -I wlan0 millenialfalcon.local