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

## Command line options

* `-i|--input=DEVICE`
    * `DEVICE` is the target name of the network interface device to be captured.
    * This identifier is passed to `pfring_open` as is.
* `--num-queues=N_QUEUES`
    * Number of PF_Ring descriptor that is associated with in-kernel queue.
    * Recommended to use multiple queues when you capture high-speed network packets; more than 10Gb.
* `-o|--output=OUTFILE`
    * `OUTFILE` is the Apache Arrow file to be written.
    * It can contain the format pattern.
* `-f|--force`
    * It enables to overwrite the output files, if exists.
* `--only-headers`
    * It dropps payload portion of the network packets.
* `--parallel-writes=N_FILES`
    * It tries to open multiple output files simultaneously.
    * In case of high-speed network capturing, contentions in the filesystem may lead the performance slowdown.
* `--chunk-size=SIZE`
    * It specifies the threshold to switch record-batch. The default value is 128MB.
    * Note that it means `Pcap2Arrow` switches to the new record-batch if usage of the current record-batch exceeds this threhold. So, record-batch size often exceeds the `SIZE`.
* `--direct-io`
    * It enables to use `O_DIRECT` to write out record batches of Apache Arrow files.
    * Due to the restriction of `O_DIRECT`, `Pcap2Arrow` aligns the record-batches on the 512bytes boundary.
* `-l|--limit=LIMIT`
    * It specifies the threshold to switch new output file. (Default is no threshold)
* `-p|--proto=PROTO`
    * It specifies the protocols to be considered in the schema definition of Apache Arrow.
    * `PROTO` is comma separated list of the protocols below.
    * Supported protocols are: `tcp4,udp4,icmp4,ipv4,tcp6,udp6,icmp6,ipv6`. `ipv4` and `ipv6` are automatically turned out when any of transport protocols are enabled.
* `-r|--rule=RULE`
    * `RULE` is [BPF (Berkeley Packet Filter)](https://en.wikipedia.org/wiki/Berkeley_Packet_Filter) string, to be applied on `pfring_set_bpf_filter()` as is.
* `-s|--stat=INTERVAL`
    * If specified, `Pcap2Arrow` prints packet capture statistics per interval.
* `-t|--threads=N_THREADS`
    * It specifies the number of worker threads (Pcap + I/O).
* `--pcap-threads=N_THREADS`
    * It specifies the maximum number of Pcap threads.

# Schema Definition

|Field Name|Data Type               |Memo|
|:---------|:-----------------------|:---|
|timestamp |Timestamp(unit=us)      |timestamp when packet is captured|
|dst_mac   |FixedSizeBinary(width=6)|destination MAC address|
|src_mac   |FixedSizeBinary(width=6)|source MAC address|
|ether_type|Uint16                  |[EtherType](https://en.wikipedia.org/wiki/EtherType); IPv4=`0x0800`, IPv6=`0x86dd`|

### Fields if [IPv4](https://en.wikipedia.org/wiki/IPv4#Packet_structure) is available

|Field Name |Data Type               |Memo|
|:----------|:-----------------------|:---|
|tos        |Uint8                   |Type of Service field.|
|ip_length  |Uint16                  |Length of IP packet including the header portion.|
|identifier |Uint16                  |Identifier of the IP packet assigned by the source.|
|fragment   |Uint16                  |Fragment offset; including the flag bits (3-bits).|
|ttl        |Uint8                   |Time to Live|
|ip_checksum|Uint16                  |IP header checksum.|
|src_addr   |FixedSizeBinary(width=4)|Source IP address.|
|dst_addr   |FixedSizeBinary(width=4)|Destination IP address.|
|ip_options |Binary                  |variable length IP options, if any|

### Fields if [IPv6](https://en.wikipedia.org/wiki/IPv6_packet#Fixed_header) is available

|Field Name |Data Type                 |Memo|
|:----------|:-------------------------|:---|
|traffic_class|Uint8                   |IPv6 Traffic class|
|flow_label|Uint32                     |Flow label|
|hop_limit|Uint8                       |Hop limit|
|src_addr6|FixedSizeBinary(width=16)   |Source IPv6 Address|
|dst_addr6|FixedSizeBinary(width=16)   |Destination IPv6 Address|
|ip6_options|List<Struct(Uint8,Binary)>|Array of (Protocol number, IPv6 option)<br>Right now, [Hop-by-Hop](https://tools.ietf.org/html/rfc8200#section-4.3) (0), [Routing](https://tools.ietf.org/html/rfc8200#section-4.4) (43), [Fragment](https://tools.ietf.org/html/rfc8200#section-4.5) (44), IPsec [Authentication Header](https://tools.ietf.org/html/rfc4302#section-2)(51), [Destination Options](https://tools.ietf.org/html/rfc8200#section-4.6) (60), [Mobility](https://tools.ietf.org/html/rfc3775#section-6.1) (135), [Host Identity Protocol](https://tools.ietf.org/html/rfc7401#section-5.1) (139), [Shim6 Protocol](https://tools.ietf.org/html/rfc5533#section-5) (140) are supported.|

Regarding of the IPv6 options, they commonly have the next protocol code at the first octet and the option length at the second octet. `ip6_options` stores a pair of its protocol code and the variable length binary except for the first two octet, as an array of `Struct(Uint8,Binary)`.

### Fields if either IPv4 or IPv6 are available

|Field Name |Data Type|Memo|
|:----------|:--------|:---|
|protocol   |Uint8    |[IP protocol number](https://en.wikipedia.org/wiki/List_of_IP_protocol_numbers) of the payload.|

### Fields if TCP or UDP are available

|Field Name |Data Type|Memo|
|:----------|:--------|:---|
|src_port   |Uint16   |Source port number|
|dst_port   |Uint16   |Destination port number|

### Fields if [TCP](https://en.wikipedia.org/wiki/Transmission_Control_Protocol#TCP_segment_structure) is available

|Field Name |Data Type|Memo|
|:----------|:--------|:---|
|seq_nr     |Uint32   |Sequence number|
|ack_nr     |Uint32   |Acknowledgment number (if ACK set)|
|tcp_flags  |Uint16   |TCP flags<br> `FIN=0x0001`, `SYN=0x0002`, `RST=0x0004`,`PSH=0x0008`,`ACK=0x0010`,`URG=0x0020`,`ECE=0x0040`,`CWR=0x0080`,`NS=0x0x0100`|
|window_sz  |Uint16   |TCP window size|
|tcp_checksum|Uint16  |TCP checksum|
|urgent_ptr |Uint16   |Urgent pointer (if URG set)|
|tcp_options|Binary   |TCP options|

### Fields if [UDP](https://en.wikipedia.org/wiki/User_Datagram_Protocol#UDP_datagram_structure) is available

|Field Name |Data Type|Memo|
|:----------|:--------|:---|
|segment_sz |Uint16   |Length of UDP portion (header+payload)|
|udp_checksum|Uint16  |UDP checksum|

### Fields if [ICMP](https://en.wikipedia.org/wiki/Internet_Control_Message_Protocol#Datagram_structure) is available

|Field Name |Data Type|Memo|
|:----------|:--------|:---|
|icmp_type  |Uint8    |[ICMP Type](https://en.wikipedia.org/wiki/Internet_Control_Message_Protocol#Control_messages)|
|icmp_code  |Uint8    |[ICMP Subtype](https://en.wikipedia.org/wiki/Internet_Control_Message_Protocol#Control_messages)|
|icmp_checksum|Uint16 |ICMP checksum|

### Fields if Payload is available

|Field Name |Data Type|Memo|
|:----------|:--------|:---|
|payload    |Binary   |Payload of the packet. If L3 is known protocol (tcp,udp or icmp), it is L3 payload. Elsewhere, L2 payload.|

# Example

### List network interfaces

```
$ ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
2: ens3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9000 qdisc mq state UP group default qlen 1000
    link/ether 1c:34:da:76:bb:8e brd ff:ff:ff:ff:ff:ff
    inet 192.168.55.106/24 brd 192.168.55.255 scope global noprefixroute ens3
       valid_lft forever preferred_lft forever
3: eno1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 00:25:90:5e:d0:66 brd ff:ff:ff:ff:ff:ff
    inet 192.168.77.106/24 brd 192.168.77.255 scope global noprefixroute eno1
       valid_lft forever preferred_lft forever
    inet6 2405:6580:3501:1d00:5c4c:b395:c5d4:8249/64 scope global dynamic noprefixroute
       valid_lft 2591929sec preferred_lft 604729sec
    inet6 fe80::4ef1:6a57:e0b9:a548/64 scope link noprefixroute
       valid_lft forever preferred_lft forever
```

### Try to capture ens3

```
$ sudo pcap2arrow -i ens3 -p tcp4,udp4,icmp4 -o /tmp/mytest.arrow --stat 2
2021-02-15   <# Recv> <# Drop> <Total Sz> <# IPv4>  <# TCP>  <# UDP> <# ICMP>
 23:40:00          0        0         0B        0        0        0        0
 23:40:02         22        0      4617B       22       22        0        0
 23:40:04          0        0         0B        0        0        0        0
 23:40:06          8        0       660B        8        8        0        0
^CStats total:
Recv packets: 30
Drop packets: 0
Total bytes: 5277
IPv4 packets: 30
TCP packets: 30
UDP packets: 0
ICMP packets: 0

$ ls -l /tmp/mytest.arrow
-rw-r--r--. 1 root root 13830 Feb 15 23:40 /tmp/mytest.arrow
```

### Look at the capture data using PyArrow

```
$ python3
Python 3.6.8 (default, Aug 24 2020, 17:57:11)
[GCC 8.3.1 20191121 (Red Hat 8.3.1-5)] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import pyarrow as pa
>>> X = pa.RecordBatchFileReader('/tmp/mytest.arrow')
>>> X.schema
timestamp: timestamp[us]
dst_mac: fixed_size_binary[6]
  -- field metadata --
  pg_type: 'pg_catalog.macaddr'
src_mac: fixed_size_binary[6]
  -- field metadata --
  pg_type: 'pg_catalog.macaddr'
ether_type: uint16
tos: uint8
ip_length: uint16
identifier: uint16
fragment: uint16
ttl: uint8
ip_checksum: uint16
src_addr: fixed_size_binary[4]
  -- field metadata --
  pg_type: 'pg_catalog.inet'
dst_addr: fixed_size_binary[4]
  -- field metadata --
  pg_type: 'pg_catalog.inet'
ip_options: binary
protocol: uint8
src_port: uint16
dst_port: uint16
seq_nr: uint32
ack_nr: uint32
tcp_flags: uint16
window_sz: uint16
tcp_checksum: uint16
urgent_ptr: uint16
tcp_options: binary
segment_sz: uint16
udp_checksum: uint16
icmp_type: uint8
icmp_code: uint8
icmp_checksum: uint16
payload: binary
>>> X.num_record_batches
1
```

The captured data (`/tmp/mytest.arrow`) has proper schema definition and 1 of record batch.

```
>>> Y = X.get_record_batch(0)
>>> Y['dst_port']
<pyarrow.lib.UInt16Array object at 0x7f6123abe828>
[
  22,
  22,
  22,
  22,
  22,
  22,
  22,
  22,
  22,
  22,
  ...
  22,
  22,
  22,
  22,
  22,
  22,
  22,
  22,
  22,
  22
]
>>> Y['ip_length']
<pyarrow.lib.UInt16Array object at 0x7f612bb72888>
[
  704,
  17408,
  13312,
  13312,
  25600,
  13312,
  93,
  88,
  52,
  52,
  ...
  96,
  120,
  15360,
  52,
  164,
  28672,
  52,
  13312,
  13312,
  52
]
```

During the above capture, I tried to connect the server using ssh, then several information (like, public keys) are exchanged between the server and client.
