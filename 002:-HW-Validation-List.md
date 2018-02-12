# Summary

This note shares the list of validated hardware configurations.
Note that our open source community never guarantee it works fine. This list just informs you the following hardware configuration passed the validation test sponsored by the provider.
Please contact to the provider for shipping availability and commercial support.

# Hardware Validation List

This section shows a list of complete systems which we have validated.

## [SuperServer SYS-1019GP-TT](https://www.supermicro.com.tw/products/system/1U/1019/SYS-1019GP-TT.cfm)

**Component List:**

|Type|Parts Name|# of items|Memo|
|:--:|:--------:|:--------:|:---|
|Barebone|SYS-1019GP-TT|1|1U Rack Server|
|CPU|Intel Xeon Gold 6126T|1|12C,24HT,2.6GHz|
|RAM|DDR4-2666 32GB DIMM|6|192GB in total|
|GPU|NVIDIA Tesla P40|1|3840C, 24GB, Pascal|
|SSD|Intel DC P4600|3|2.0TB, HHHL|
|HDD|2.0TB (SATA; 2.5inch; 7.2krpm)|6||
|N/W|Built-in 10Gb ethernet|2||
|Misc|RSC-R1UG-2E8G-UP|1|Left Riser Card for dual PCIe x8 slot, instead of solo PCIe x16 slot|

**Installation Note**
- `NVIDIA Tesla P40` GPU is installed on the left PCIe slot (x16) from the rear. 
- `Intel DC P4600` SSDs are installed on the center PCIe slot (x16), right upper/lower PCIe slot (x8) from the rear.

**Softwares on validation**
- CentOS 7.4 (kernel: 3.10.0-693.17.1.el7, glibc-2.17-196.el7_4.2)
- CUDA 9.1 + nvidia driver 387.26
- PostgreSQL 10.1
- PG-Strom v2.0

**Provider Info**
- Provider
    - HeteroDB,Inc
- Contact
    - contact@heterodb.com

# NVMe-SSD Validation List

This section shows a list of NVMe-SSD systems which we have validated using micro test.

|Vendor|Model|Form|Capacity|SeqRead [MB/s]|PCIe Spec|Memo|
|:-------:|:-----------|:---:|:-----|:-------:|:-----------|:---|
|Intel    |750 SSD     |HHHL |400GB |2200MB/s |PCIe 3.0 x4 ||
|Samsung  |PRO 960SSD  |M.2  |512GB |3500MB/s |PCIe 3.0 x4 ||
|HGST     |SN260       |HHHL |7.6TB |6100MB/s |PCIe 3.0 x8 |via carrier board|
|Intel    |DC P4600    |HHHL |2.0TB |3200MB/s |PCIe 3.0 x4 ||
