***Notice***: This matrix does not guarantee you can run PG-Strom on the device as expected. A limited number of GPU models are actually tested by the PG-Strom development team, however, most of availability information is based on the specification. Please use this matrix with your own responsibility.

## Turing Architecture
|GPU Model|Tested|PG-Strom v2|with NVMe|CC|# of cores|RAM|Memory Band|
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|NVIDIA T4|No|OK|**Need Information**|7.5|2560|16GB|320GB/s|
|RTX 2080 Ti|No|OK|No|7.5|4352|11GB|616GB/s|
|RTX 2080|No|OK|No|7.5|2944|8GB|448GB/s|
|RTX 2070|No|OK|No|7.5|2304|8GB|448GB/s|
|RTX 2060|No|OK|No|7.5|1920|6GB|336GB/s|

## Volta Architecture
|GPU Model|Tested|PG-Strom v2|with NVMe|CC|# of cores|RAM|Memory Band|
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|Tesla V100|**Yes**|OK|Yes|7.0|5120|16GB|900GB/s|
|TITAN V|No|OK|No|7.0|5120|12GB|652GB/s|

## Pascal Architecture
|GPU Model|Tested|PG-Strom v2|with NVMe|CC|# of cores|RAM|Memory Band|
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|Tesla P100  |**Yes**|OK|Yes|6.0|3584|16GB|732GB/s|
|Tesla P100  |No|OK|Yes|6.0|3584|12GB|549GB/s|
|Tesla P40   |**Yes**|OK|Yes|6.1|3840|24GB|346GB/s|
|Tesla P4    |No|OK|No|6.1|2560|8GB|192GB/s|
|Titan X     |No|OK|No|6.1|3584|12GB|480GB/s|
|GTX 1080 Ti |**Yes**|OK|No|6.1|3584|11GB|484GB/s|
|GTX 1080    |**Yes**|OK|No|6.1|2560|8GB|320GB/s|
|GTX 1070    |No|OK|No|6.1|1920|8GB|256GB/s|
|GTX 1060    |No|unrecommended|No|6.1|1280|6GB|192GB/s|
|GTX 1060    |No|unrecommended|No|6.1|1152|3GB|192GB/s|
|GTX 1050 Ti |No|unrecommended|No|6.1|768|4GB|112GB/s|
|GTX 1050    |No|unrecommended|No|6.1|640|2GB|112GB/s|
|GTX 1030    |No|unrecommended|No|6.1|384|2GB|48GB/s|

## Maxwell Architecture
**Sorry, all the Maxwell architecture are NOT supported.**

## Kepler Generation
**Sorry, all the Kepler architecture are NOT supported.**