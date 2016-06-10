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

We are not using the widely used [Edimax EW-7811UN](http://www.edimax.com/edimax/merchandise/merchandise_detail/data/edimax/global/wireless_adapters_n150/ew-7811un/) since it has been observed that __Edimax USB Adaptors__ are *incompatible* to work in __Ad-Hoc Mode__ hence are __not recommended__ to be used for __TWIN__

Source: [Ad-Hoc Incompatibility with Edimax Adapters](http://stackoverflow.com/questions/34157743/raspberry-pi-and-edimax-7811un-incompatibility-in-ad-hoc-mode)

[[images/Edimax.jpg]]

Our Choice for WLAN USB Adapters are [LogiLink WL0145A v1.0](http://logilink.de/Suche/WL0145A) since they are capable to be used in __Ad-Hoc Mode__ with the Raspberry-Pis. In general it is recommended to use USB Adapters that have the __RALINK RT5370 Driver__ in them.

A simple way to check the driver of your USB Adapter is using the following command on your Raspberry Pi's terminal:

	$lsusb | grep -i "ralink"
	Bus 001 Device 004: ID 148f:5370 Ralink Technology, Corp. RT5370 Wireless Adapter


[[images/logilink.jpg]]


## Power Supply

The USB WLAN Adapters with Raspberry Pi-2's require a Power Adapters with following ratings:

> Input: 100-240 V ~ 50/60 Hz 0.3A
> Output: 5 V - 2.1A / 5.2 V - 2.1A

The __2A__ adapters are a necessity in order to drive the USB WLAN Adapters.

We use [CabStone](http://www.cabstone.com/en/products/charging-devices/productview/usb_netzteil/) and [Goobay](www.goobay.de) Power Supplies.

### Measurements for USB WLAN Adapters

Measurements have shown the following results when the USB WLAN Adapter is connected to the Raspberry Pi with the above mentioned Power Supplies

__P__<sub>tx</sub> = __20 dBm__ and __0 dBm__ of the LogiLink USB WLAN Adapter

Current : ~ __0.09 A__ to __0.1 A__
Voltage : __5.04 V__

[[images/setup1.jpg]]


## Sensor Nodes

We will be conducting our tests presently with [Zolertia Z1](http://zolertia.io/product/hardware/z1-platform) which function with various Operating Systems such as __Contiki-OS__ and __RIOT-OS__

[[images/Z1.jpg]]


## USB-Switch (Isolation Board)

We have designed an Isolation Board for control the Power Supply to the above mentioned Sensor Nodes. The [Schematics](https://github.com/ComNets-Bremen/TWIN/tree/master/PCB-Layouts/USB-Switch)

[[images/USBSwitch.jpg]]

# TWIN

Here is how the complete __TWIN node__ looks like:

[[images/finalSetup.jpg]]
