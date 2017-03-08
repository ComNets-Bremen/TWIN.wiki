Each TWIN Node comprises of the following:

1. __Raspberry Pi-2 Model B__

2. __USB 802.11 WLAN Adaptor__

3. __Isolation (USB-Switch) Board__

4. __Sensor Node__

## Raspberry Pi-2 Model B

Currently we are using [Raspberry Pi-2 Model B](https://www.raspberrypi.org/products/raspberry-pi-2-model-b/). The major tasks performed by the Pi are:

* Listening to the Backchannel

* Decoding OTA Firmware update

* Propagating the Firmware to other TWIN Nodes

* Uploading the Firmware to the Sensor Node

* Controlling the Isolation Board via GPIO Pins

* Sending important Logs back

[[images/RPI2.jpg]]

### Features

* 1 GB RAM

* 40 GPIO Pins

* Easy Availability

* Quick Setup

## Wireless 802.11 WLAN USB Adapter

* __LogiLink WL0145A v1.0/v2.0__

Only [LogiLink WL0145A v1.0/v2.0](http://logilink.de/Suche/WL0145A) is capable to be used in Ad-Hoc Mode with the Raspberry-Pis with __Raspbian Jessie Lite 8.0__. In general it is recommended to use USB Adaptors that have the __RALINK RT5370 Driver__ or __Ralink R8188EU Driver__ in them.

A simple way to check the driver of your USB Adapter is using the following command on your Raspberry Pi's terminal:

	~$ lsusb | grep -i "ralink"
	Bus 001 Device 004: ID 148f:5370 Ralink Technology, Corp. RT5370 Wireless Adapter

to check the driver module:

	~$ lsmod | grep "cfg80211"

which should give you `r8188eu` or `rt2x00lib`

[[images/logilink.jpg]]

### Incompatible USB WLAN Adaptors for Ad-Hoc Operations

* __Edimax EW-7811UN__ or any WLAN dongle with `8192cu` driver module on it.


## Power Supply

The USB WLAN Adapters with Raspberry Pi-2's require a Power Adaptors with following ratings:

> Input: 100-240 V ~ 50/60 Hz 0.3A
> Output: 5 V - 2.1A / 5.2 V - 2.1A

The __2A__ adapters are a necessity in order to drive the USB WLAN Adapters.

We use [CabStone](http://www.cabstone.com/en/products/charging-devices/productview/usb_netzteil/) and [Goobay](www.goobay.de) Power Supplies.


[[images/setup1.jpg]]


## Sensor Nodes

We will be conducting our tests presently with [Zolertia Z1](http://zolertia.io/product/hardware/z1-platform) which function with various Operating Systems such as __Contiki-OS__ and __RIOT-OS__ but any __MSP430F2xx__ based Sensor Nodes are compatible. Z1 Nodes with Lithium Polymer(LiPo) batteries with ratings *800mAh, 3.7V* are used

[[images/Z1.jpg]]


## USB-Switch (Isolation Board)

We have designed an Isolation Board for control the Power Supply to the above mentioned Sensor Nodes. The [Schematics](https://github.com/ComNets-Bremen/TWIN/tree/master/PCB-Layouts/USB-Switch)

[[images/USBSwitch.jpg]]

A detailed schematic of the Isolation Board Functionality is provided in the Figure below:

[[images/isolationBoard1.jpg]]

__NOTE__: Modifications of the USB-Switch are currently ongoing


# TWIN Node

Here is how the complete __TWIN node__ looks like:

[[images/twinNode.jpg]]

(The USB-Switch will be controlled using __GPIO Pins__)
