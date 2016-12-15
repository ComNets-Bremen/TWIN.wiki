## Operating-System for Raspberry Pis

We are using [__Raspbian Jessie Lite__](https://www.raspberrypi.org/downloads/raspbian/).

Micro SD cards with __8GB__ or more can be used since __Jessie Lite__ is a minimal image which uses at most __2GB__.

Follow [this tutorial](https://www.raspberrypi.org/documentation/installation/installing-images/README.md) to write an Image onto the micro SD Card.

## Backchannel Setup

__TWIN nodes__ are independent from the *Infrastructure mode*. They do not require any Router.

We use the __IPv6 Link-Local Addressing Scheme__ here which have the `fe80::` suffix value and are unique to each interface.

An example IPv6 Link-Local Address may look something like : `fe80::11aa:bbff:fecc:ddee` which is
derived from a hypothetical __WLAN Hardware Address: 10:aa:bb:cc:dd:ee__


## Setting Up the TWIN Node

* A `bootstrap.sh` file is used to configure the complete Pi automatically for the end user.

* Users need to run the script with root privileges:

        sudo ./bootstrap.sh

* It is necessary to connect your Pi to the Internet to run the bootstrap script and download the
necessary dependencies

* It is highly recommended to use an Ethernet based Internet connection while setting up __TWIN Nodes__

* __NOTE__: provisions for skipping the `apt` updates and upgrades can be done by adding the `skip-apt` argument to the script

        sudo ./boostrap.sh skip-apt

## Bootstrap

A complete understanding of the setup steps can be observed in the [boostrap.sh bash script](https://github.com/ComNets-Bremen/TWIN/blob/master/boostrap.sh)

Current bootstrapping script sets the following on the Pi:

* Sets __Ad-Hoc__ mode of operation with

	* __T<sub>x</sub>__ Power set to __0dBm__

	* __ESSID__ set to __pi-adhoc__

	* __WLAN Channel__ set to __6__

* Changes the `/etc/network/interfaces` file with

	* setting `wlan0` as IPv6 Auto configuration

* Changes the `/etc/dhcpcd.conf` with

	* Denying `wlan0` for any __DHCP__ offers

	* Uses __SLAAC__ for setting up the IPv6 Link-Local Addresses

* Disables `dhcpcd.service` which takes a considerable amount of time for Pi to boot.

* Disables IPv6 on the `eth0` interface

* Automatically downloads necessary __apt__ dependencies and python __pip__ modules
	
* Creates necessary file and directories for the Framework in the `/home/pi/` directory

* Creates a `crontab` for starting the Backchannel on reboot of Pi