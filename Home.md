# TWIN: A Flexible Testbed for Wireless Sensor Networks

!(TWIN Node Logo)(https://raw.githubusercontent.com/ComNets-Bremen/TWIN/master/img/twinnode_final.png)

Welcome to the __TWIN Node__ Testbed Wiki Page.

Unlike other well-known Testbeds for Wireless Sensor Networks (WSNs), __TWIN__ provides a cable-free *Backchannel*, i.e. instead of using *Active USB-cables*, the back channel here is __IEEE 802.11 WLAN__. Each node in the testbed is known as __TWIN Node__ which comprises of the following:

* __Raspberry Pi 2 Model B__

* __USB Isolation Board__

* __Sensor Node__

## Features

* *Ad-Hoc* mode of operation in __802.11 WLAN__. No dependency on __Infrastructure Mode__

* Over The Air (OTA) programming for TWIN Nodes

* Compliance with Operation Systems like [Contiki-OS](http://contiki-os.org), [RIOT-OS](http://riot-os.org/)

* Compliance with various Sensor Nodes (Zolertia Z1, TelosB)

* Remote Monitoring of Sensor Node Battery Life

* *Physical Isolation* from USB-Power Source and sensor node when operating in *Battery Mode* using [USB-Switch](https://github.com/ComNets-Bremen/TWIN/tree/master/PCB-Layouts/USB-Switch)

* Novel Data Dissemination protocol for Back-Channel [Sprinkler](https://github.com/ComNets-Bremen/TWIN/wiki/Sprinkler)
