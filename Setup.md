## Quick Setup

### Firmware for Raspberry Pi-2

We use out-of-the-box __NOOBS__ which has the following configuration:

    cat /etc/debian_version
    7.8

    cat /etc/os-release
    PRETTY_NAME="Raspbian GNU/Linux 7 (wheezy)"
	NAME="Raspbian GNU/Linux"
	VERSION_ID="7"
	VERSION="7 (wheezy)"
	ID=raspbian
	ID_LIKE=debian

We prefer `debian_version` to be __7.10__ for the USB WLAN Adapters to function in Ad-Hoc mode

	$sudo su
	# apt-get update
	# apt-get upgrade

### Network Setup

__TWIN nodes__ are independent from the *Infrastructure mode*. They do not require any Router nor an IPv4 Address.

We use the __IPv6 Link-Local Addressing Scheme__ here which have the `fe80::` value and are unique to each interface.

An example IPv6 Link-Local Address may look something like : `fe80::7edd:aaff:febb:ccdd`

## Setup Steps
Note you must be __root__ to perform below mentioned configurations. Use `sudo su` and proceed.

1. firstly backup the original `/etc/network/interfaces` and then perform changes to the original file

        cp /etc/network/interfaces /etc/network/interfaces.backup
        
        nano /etc/network/interfaces

2. it is recommended to keep `dhcp` running on the `eth0` for any off-air Firmware or System upgrades and use `wlan0` for Ad-Hoc
	
	```
	##### interfaces file content
	auto lo
	iface eth0 inet dhcp
	auto wlan0
	allow hot-plug wlan0
	```

3. add `ipv6` Kernel Module on startup using the following script

	```
	nano /etc/modules
	##### content of modules file
	snd-bcm2835
	## add ipv6 module here
	ipv6
	```
4. enable __SSH__ on the Pi by typing `raspi-config` and in __Advanced Options__ go to __SSH__ and enable it

5. you will need to configure your `wlan0` interface in Ad-Hoc mode with appropriate information about your Ad-Hoc network such as your 
__ESSID__ and __Channel__ number. This can done at Boot time

	```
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
	```
6. finally reboot your pi using the command `reboot`

Once the Pi has been rebooted use another Pi or a Laptop which has been configured to the same Ad-Hoc Mode to check the Connectivity. Or you can login to the Pi
and check the connectivity accordingly using the `ifconfig wlan0` command

	$ ifconfig wlan0
	wlan0 Link encap:Ethernet  HWaddr 7c:dd:90:a1:cf:17  <===== Your MAC Address
          inet6 addr: fe80::aabb:ccff:fedd:eeff/64 Scope:Link  <==== Your Link-Layer Address is up (derived from MAC addr)
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1


If you use another Ad-Hoc device, remember that your Device's (Pi/Laptop) `wlan0` should also have the same `essid` and `channel` values with a similar configuration of IPv6 as mentioned above. You can check the Network connectivity using `ping6`

	ping6 -I wlan0 fe80::aabb:ccff:fedd:eeff

you should be able to ping your Pi without an IPv4 Address nor any __DHCP__ Configuration!

### Reaching Pis Using Names

IPv6 Link-Local Addresses are long and tedious to remember, hence reaching your Pi with an appropriate name would make things easier!

We can rename our Pi and use this name with `ping6` instead of the `fe80::` address

1. on your Pi (as root):

		nano /etc/hosts
		
the file will show the following content:

	```
	127.0.0.1       localhost
	::1             localhost ip6-localhost ip6-loopback
	fe00::0         ip6-localnet
	ff00::0         ip6-mcastprefix
	ff02::1         ip6-allnodes
	ff02::2         ip6-allrouters

	127.0.1.1      	raspberrypi
	```
change the name at next to the address `127.0.1.1` to something you want the Pi to be called. Be Creative! For instance:

	`127.0.1.1		millenialfalcon`

2. use the same name to change the content of the file at `/etc/hostname`:

	```
	echo 'millenialfalcon' > /etc/hostname

	cat /etc/hostname # should give you the changed name
	millenialfalcon
	```

3. commit the changes using the following:

	`/etc/init.d/hostname.sh`

4. You can access your Pi using the mDNS suite called __Avahi-Daemon__ which uses the `.local` suffix to identify nodes using the mDNS Query

	`apt-get install avahi-daemon`

5. finally reboot your Pi and you should be reachable to it via the name you have given along with `ping6`

	`ping6 -I wlan0 millenialfalcon.local` 