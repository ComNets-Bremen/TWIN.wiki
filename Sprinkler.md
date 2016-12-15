In order to disseminate firmware over the TWIN Backchannel we use a combination of two methods:

1. [__Trickle Algorithm__](https://tools.ietf.org/html/rfc6206): allows the __TWIN Nodes__ within a network to keep checking for OTA updates with minimum *Talking* when all nodes have the same update.This is useful to keep the ubiquitous __2.4 GHz__ less occupied and providing less hinderance to the __IEEE 802.15.4__ based Sensor Node operations.

2. [__Luby Transform Codes__](https://en.wikipedia.org/wiki/Luby_transform_code): a rateless encoding scheme for Erasure channels. LT-Codes are used for effective data dissemination over the __WLAN Backchannel__.

We call the combination as __Sprinkler Protocol__.

## Defined Parameters

### Trickle

* __I<sub>min</sub>__ = 10 seconds

* __I<sub>max</sub>__ = 5 (2<sup>5</sup> = 320 seconds)

* __k__(redundancy factor) = 1

### LT-Codes

* __Block Size__ = 1452 Bytes

* _c_ = 0.1

* **delta** = 0.5

## Sources

* [LT-Codes Implementation by Anson Rosenthal](https://github.com/anrosent/LT-code) published under the __MIT License__.

* [Implementation of Trickle Algorithm](https://github.com/tcheneau/simpleRPL/blob/master/RPL/trickle.py) published under the __Public Domain__ License of National Institute of Science and Technology.