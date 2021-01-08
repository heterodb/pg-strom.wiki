# Summary

This note shares the list of validated hardware configurations.
Note that our open source community never guarantee it works fine. This list just informs you the following hardware configuration passed the validation test sponsored by the provider.
Please contact to the provider for shipping availability and commercial support.

# Hardware Validation List

This section shows a list of complete systems which we have validated.

## [SuperServer SYS-4029GP-TRT](https://www.supermicro.com/en/products/system/4U/4029/SYS-4029GP-TRT.cfm)

**Component List:**

|Type|Parts Name|# of items|Memo|
|:--:|:--------:|:--------:|:---|
|Chassis|SYS-4029GP-TRT|1|4U Rack Server|
|CPU|Intel Xeon Gold 6226|2|12C,24HT,2.7GHz|
|RAM|DDR4-2933 16GB DIMM|12|192GB in total|
|GPU|NVIDIA Tesla V100|4|5120C, 16GB/32GB, Volta|
|SSD|Intel DC P4510|16|1.0TB, U.2|
|N/W|Built-in 10Gb ethernet|2||

- **Installation Note**
    - `NVIDIA Tesla V100` GPUs are installed on the slot 1,3,9 and 11 (x16)
    - PCIe direct attach host bus adopter cards are installed on the slot 2,4,8 and 10 (x16). HBA card host 4 of `Intel DC P4510` SSDs for each.
- **Provider Info**
    - HeteroDB,Inc
    - Location: Tokyo/Japan
    - Contact: contact@heterodb.com

## [SuperServer SYS-1019GP-TT](https://www.supermicro.com.tw/products/system/1U/1019/SYS-1019GP-TT.cfm)

**Component List:**

|Type|Parts Name|# of items|Memo|
|:--:|:--------:|:--------:|:---|
|Chassis|SYS-1019GP-TT|1|1U Rack Server|
|CPU|Intel Xeon Gold 6126T|1|12C,24HT,2.6GHz|
|RAM|DDR4-2666 32GB DIMM|6|192GB in total|
|GPU|NVIDIA Tesla P40|1|3840C, 24GB, Pascal|
|SSD|Intel DC P4600|3|2.0TB, HHHL|
|N/W|Built-in 10Gb ethernet|2||

- **Installation Note**
    - `NVIDIA Tesla P40` GPU is installed on the left PCIe slot (x16) from the rear. 
    - `Intel DC P4600` SSDs are installed on the center PCIe slot (x16), right upper/lower PCIe slot (x8) (by riser card) from the rear.
- **Provider Info**
    - HeteroDB,Inc
    - Location: Tokyo/Japan
    - Contact: contact@heterodb.com

# Software Support List

## General Requirement

- **Operating System**
    - Red Hat Enterprise Server 7.4 or later (x86_64)
    - CentOS 7.4 or later (x86_64)
- **CUDA Toolkit**
    - NVIDIA CUDA Toolkit 10.1
- **PostgreSQL**
    - PostgreSQL v9.6.x
    - PostgreSQL v10.x
    - PostgreSQL v11.x
    - PostgreSQL v12.x

# FYI: NVMe-SSD models which we had run

This section shows a list of NVMe-SSD systems which we have tested in the past.

|Vendor|Model|Form|Capacity|SeqRead [MB/s]|PCIe Spec|Memo|
|:-------:|:-----------|:---:|:-----|:-------:|:-----------|:---|
|Intel    |DC P4510    |U.2  |1.0TB |2850MB/s |PCIe 3.0 x4 ||
|Intel    |DC P4511    |M.2  |1.0TB |1950MB/s |PCIe 3.0 x4 |using carrier board|
|Intel    |DC P4600    |HHHL |2.0TB |3200MB/s |PCIe 3.0 x4 ||
|HGST     |SN260       |HHHL |7.6TB |6100MB/s |PCIe 3.0 x8 ||
|Samsung  |PRO 960SSD  |M.2  |512GB |3500MB/s |PCIe 3.0 x4 |using carrier board|
|Intel    |750 SSD     |HHHL |400GB |2200MB/s |PCIe 3.0 x4 ||