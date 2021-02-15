# What is Pcap2Arrow

`Pcap2Arrow` is a standalone command that captures network packets from a network interface (or read preliminary captured PCAP files) and convert them into [Apache Arrow](https://arrow.apache.org/) files.

Apache Arrow is a column-oriented data format designed for analytics workloads, supported by various data analytics tools like: Python (PyArrow), PG-Strom (Arrow_Fdw), and so on...

![System Overvoew](images/804_pcap2arrow_overview.png)

## Characteristics
* `Pcap2Arrow` internally uses [PF_Ring](https://www.ntop.org/products/packet-capture/pf_ring/) to capture high-speed network packets with minimum losses.
* Designed to maximize the capability of multi-core CPUs with multi-threading.
* Capable to capture up to 100Gb traffic (depending on your hardware).
* Support of structured schema for TCP,UDP,ICMP on IPv4/IPv6 for each.
* No need to import the captured data to database systemc, just file copying.

# Installation

## Prerequisites
* `libpcap`
    * run `dnf install libpcap-devel`
* `pfring` (library and kernel module)
    * see [https://packages.ntop.org/](https://packages.ntop.org/)
* Linux operating system supported distribution by PF_RING
* GNU C Compiler

## Step to install

```
$ git clone https://github.com/heterodb/pg-strom.git
$ cd pg-strom
$ make -C pcap2arrow
$ sudo make -C pcap2arrow install
```

# Usage

```
$ pcap2arrow -h
usage: pcap2arrow [OPTIONS] [<pcap files>...]

OPTIONS:
  -i|--input=DEVICE
       specifies a network device to capture packet.
     --num-queues=<N_QUEUE> : num of PF-RING queues.
  -o|--output=<output file; with format>
       filename format can contains:         %i : interface name
         %Y : year in 4-digits
         %y : year in 2-digits
         %m : month in 2-digits
         %d : day in 2-digits
         %H : hour in 2-digits
         %M : minute in 2-digits
         %S : second in 2-digits
         %q : sequence number for each output files
       default is '/tmp/pcap_%i_%y%m%d_%H%M%S.arrow'
  -f|--force : overwrite file, even if exists
     --only-headers: disables capture of payload
     --parallel-write=N_FILES
       opens multiple output files simultaneously (default: 1)
     --chunk-size=<SIZE> : size of record batch (default: 128MB)
     --direct-io : enables O_DIRECT for write-i/o
  -l|--limit=<LIMIT> : (default: no limit)
  -p|--protocol=<PROTO>
       <PROTO> is a comma separated string contains
       the following tokens:
         tcp4, udp4, icmp4, ipv4, tcp6, udp6, icmp6, ipv66
       (default: 'tcp4,udp4,icmp4')
  -r|--rule=<RULE> : packet filtering rules
       (default: none; valid only capturing mode)
  -s|--stat[=INTERVAL]
       enables to print statistics per INTERVAL
  -t|--threads=<NUM of threads>
     --pcap-threads=<NUM of threads>
  -h|--help    : shows this message

  Copyright (C) 2020-2021 HeteroDB,Inc <contact@heterodb.com>
  Copyright (C) 2020-2021 KaiGai Kohei <kaigai@kaigai.gr.jp>
```




# Schema Definition







# Example

