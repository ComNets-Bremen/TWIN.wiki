## Droplets and Packet over the Back-Channel

The concept of Data Dissemination over the Back-Channel for __TWIN Nodes__ rests on:

* Physical Layer : __PHY 802.11 WLAN__

* MAC Layer : __MAC 802.11 WLAN CSMA/CA__

* Network Layer : __IPv6__

* Transport Layer : __UDP__


We refer to each Packet send via the LT-Code as *Droplet*, a common terminology for packets used
in Fountain Coding Schemes.

A complete overview of the Packet over the Back-Channel is as follows:

[[images/Packet.jpg]]

## LT-Droplet

Each Luby-Tranform encoded Data has the following structure based on the [LT-Code API](https://github.com/anrosent/LT-code):

[[images/droplet.jpg]]