## Raspberry Pi-2 Model B

Currently we are using [Raspberry Pi-2 Model B](https://www.raspberrypi.org/products/raspberry-pi-2-model-b/) for 
purpose that concern Firmware Management, Power Management for Sensor Nodes.

[[images/RPI2.jpg]]

### Features

* 1 GB RAM

* 40 GPIO Pins

* Cost Effectiveness

* Easy Availability

* Quick Setup

## Wireless 802.11 WLAN USB Adapter

We are not using the widely used [Edimax EW-7811UN](http://www.edimax.com/edimax/merchandise/merchandise_detail/data/edimax/global/wireless_adapters_n150/ew-7811un/) since I has been observed that __Edimax USB Adaptors__ are *incompatible* to work in __Ad-Hoc Mode__ hence are __not recommended__ to be used for __TWIN__

Source: [Ad-Hoc Incompatibility with Edimax Adapters](http://stackoverflow.com/questions/34157743/raspberry-pi-and-edimax-7811un-incompatibility-in-ad-hoc-mode)

[[images/Edimax.jpg]]

Our Choice for WLAN USB Adapters are [LogiLink WL0145A v1.0](http://logilink.de/Suche/WL0145A) since they are capable to be used in __Ad-Hoc Mode__ with the Raspberry-Pis. In general it is recommended to use USB Adapters that have the __RALINK RTL5370 Driver__ in them.

A simple way to check the driver of your USB Adapter is using the following command on your Raspberry Pi's terminal:

	$lsusb

[[images/logilink.jpg]]