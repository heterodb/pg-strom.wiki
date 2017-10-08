***Notice***: This matrix does not guarantee you can run PG-Strom on the device as expected. A limited number of GPU models are actually tested by the PG-Strom development team, however, most of availability information is based on the specification. Please use this matrix with your own responsibility.

## Pascal Generation
|GPU Model|Tested|PG-Strom v1|NVMe-Strom|CC|# of cores|RAM|Memory Band|
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|Tesla P100  |No|OK|Yes|6.0|3584|16GB|732GB/s|
|Tesla P100  |No|OK|Yes|6.0|3584|12GB|549GB/s|
|Tesla P40   |***Yes***|OK|Yes|6.1|3840|24GB|346GB/s|
|Tesla P4    |No|OK|No|6.1|2560|8GB|192GB/s|
|Quadro GP100|No|OK|No|6.0|3584|16GB|717GB/s|
|Quadro P6000|No|OK|No|6.1|3840|24GB|433GB/s|
|Quadro P5000|No|OK|No|6.1|2560|16GB|288GB/s|
|Quadro P4000|No|OK|No|6.1|1792|8GB|243GB/s|
|Quadro P2000|No|unrecommended|No|6.1|1024|5GB|140GB/s|
|Quadro P1000|No|unrecommended|No|6.1|640|4GB|140GB/s|
|Quadro P600 |No|unrecommended|No|6.1|384|2GB|64GB/s|
|Quadro P400 |No|unrecommended|No|6.1|256|2GB|32GB/s|
|Titan X     |No|OK|No|6.1|3584|12GB|480GB/s|
|GTX 1080 Ti |***Yes***|OK|No|6.1|3584|11GB|484GB/s|
|GTX 1080    |***Yes***|OK|No|6.1|2560|8GB|320GB/s|
|GTX 1070    |No|OK|No|6.1|1920|8GB|256GB/s|
|GTX 1060    |No|unrecommended|No|6.1|1280|6GB|192GB/s|
|GTX 1060    |No|unrecommended|No|6.1|1152|3GB|192GB/s|
|GTX 1050 Ti |No|unrecommended|No|6.1|768|4GB|112GB/s|
|GTX 1050    |No|unrecommended|No|6.1|640|2GB|112GB/s|
|GTX 1030    |No|unrecommended|No|6.1|384|2GB|48GB/s|


## Maxwell Generation
|GPU Model|Tested|PG-Strom v1|NVMe-Strom|CC|# of cores|RAM|Memory Band|
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|Tesla M60   |No|OK|Yes|5.2|2048|8GB|160GB/s|
|Tesla M40   |***Yes***|OK|Yes|5.2|3072|12GB|288GB/s|
|Tesla M10   |No|unrecommended|No|5.0|640|8GB|83GB/s|
|Tesla M4    |No|unrecommended|No|5.2|1024|4GB|88GB/s|
|Quadro M6000|No|OK|No|5.2|3072|24GB|317GB/s|
|Quadro M6000|No|OK|No|5.2|3072|12GB|317GB/s|
|Quadro M5000|No|OK|No|5.2|2048|8GB|211GB/s|
|Quadro M4000|No|OK|No|5.2|1664|8GB|192GB/s|
|Quadro M2000|No|unrecommended|No|5.2|768|4GB|106GB/s|
|Quadro K2200|No|unrecommended|No|5.0|640|4GB|80GB/s|
|Quadro K1200|No|unrecommended|No|5.0|512|4GB|80GB/s|
|Quadro K620|No|unrecommended|No|5.0|384|2GB|29GB/s|
|GTX Titan X|No|OK|No|5.2|3072|12GB|336.5GB/s|
|GTX 980 Ti|No|OK|No|5.2|2816|6GB|336.5GB/s|
|GTX 980|***Yes***|OK|No|5.2|2048|4GB|224GB/s|
|GTX 970|***Yes***|OK|No|5.2|1664|4GB|224GB/s|
|GTX 960(OEM)|No|unrecommended|No|5.2|1280|3GB|120GB/s|
|GTX 960|No|unrecommended|No|5.2|1024|2GB|112GB/s|
|GTX 950(OEM)|No|unrecommended|No|5.2|1024|2GB|80GB/s|
|GTX 950|No|unrecommended|No|5.2|768|2GB|105.6GB/s|
|GTX 750 Ti|***Yes***|unrecommended|No|5.0|640|2GB|86.4GB/s|

## Kepler Generation
|GPU Model|Tested|PG-Strom v1|NVMe-Strom|CC|# of cores|RAM|Memory Band|
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|Tesla K80|No|OK|Yes|3.7|2496|12GB|240GB/s|
|Tesla K40|No|OK|Yes|3.5|2880|12GB|288GB/s|
|Tesla K20x|No|OK|No|3.5|2688|6GB|250GB/s|
|Tesla K20|***Yes***|OK|No|3.5|2496|5GB|208GB/s|
|Tesla K10|No|Not work|No|3.0|1536|4GB|160GB/s|
|GRID K520|No|Not work|No|3.0|1536|4GB|???|
|GRID K340|No|Not work|No|3.0|384|1GB|???|
|Quadro K6000|No|OK|No|3.5|2880|12GB|288GB/s|
|Quadro K5200|No|OK|No|3.5|2304|8GB|192GB/s|
|Quadro K5000|No|Not work|No|3.0|1536|4GB|173GB/s|
|Quadro K4200|No|Not work|No|3.0|1344|4GB|173GB/s|
|Quadro K4000|No|Not work|No|3.0|768|3GB|134GB/s|
|Quadro K2000|No|Not work|No|3.0|384|2GB|64GB/s|
|Quadro K600|No|Not work|No|3.0|192|1GB|29GB/s|
|Quadro K420|No|Not work|No|3.0|192|2GB|29GB/s|
|GTX Titan Z|No|OK|No|3.5|2880|6GB|336GB/s|
|GTX Titan Black|No|OK|No|3.5|2880|6GB|336GB/s|
|GTX Titan|No|OK|No|3.5|2688|6GB|288.4GB/s|
|GTX 780 Ti|No|OK|No|3.5|2880|3GB|336GB/s|
|GTX 780|No|OK|No|3.5|2304|3GB|288.4GB/s|
|GTX 770|No|Not works|No|3.0|1536|2GB|224.3GB/s|
|GTX 760Ti|No|Not works|No|3.0|1344|2GB|192GB/s|
|GTX 760|No|Not works|No|3.0|1152|2GB|192.2GB/s|
|GTX 690|No|Not works|No|3.0|1536|2GB|192.2GB/s|
|GTX 680|No|Not works|No|3.0|1536|2GB|192.2GB/s|
|GTX 670|No|Not works|No|3.0|1344|2GB|192.2GB/s|
|GTX 660 Ti|No|Not works|No|3.0|1344|2GB|144.2GB/s|
|GTX 660|No|Not works|No|3.0|960|2GB|144.2GB/s|
|GTX 650 Ti Boost|No|Not works|No|3.0|768|2GB|144.2GB/s|
|GTX 650 Ti|No|Not works|No|3.0|768|1GB|86.4GB/s|
|GTX 650|No|Not works|No|3.0|384|1GB|80GB/s|

