In order to disseminate firmware over the TWIN Backchannel we use a combination of two methods:

1. [__Trickle Algorithm__](https://tools.ietf.org/html/rfc6206)

2. [__Luby Transform Codes__](https://en.wikipedia.org/wiki/Luby_transform_code)

We call the combination as __Sprinkler Protocol__

## Defined Parameters

### Trickle

* __I<sub>min</sub>__ = 10 seconds

* __I<sub>max</sub>__ = 5 (2<sup>5</sup> = 320 seconds)

* __k__ = 1

### LT-Codes

* __Block Size__ = 1452 Bytes

* _c_ = 0.1

* ![equation](http://www.sciweavers.org/tex2img.php?eq=%20%5Cdelta%20&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0) = 0.5