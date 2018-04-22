# Summary
This note introduces the brief features list and schedule that PG-Strom development team plans to implement in the near future.

# Description

## Top-5 Max attention features
* BRIN Index support
* PostgreSQL v11 support
* cuPy data format support at gstore_fdw
* GPU device function with returns varlena type
* NVMe-over-Fabric support

## Idea of New Features
* BRIN Index support
    * An improvement for time-series analytics
* PostgreSQL v11 support
    * Enhancement towards multi-GPUs platform
    * Edge-query execution with external PCIe I/O box
    * Automatic PCIe topology optimization
    * The upcoming PostgreSQL v11 shall have hash-partitioning and parallel-append. These are the key features to support multiple GPUs platform, because prior CPU parallel execution does not run background workers on multiple tables in parallel. Thus, we could not use multiple NVMe-SSDs on behalf of tablespace, and it also means we can (usually) activate only one GPU device which is closest to the NVMe-SSD at once.
* Mixed custom PL/CUDA function support
    * It allows to use custom GPU-code as a part of WHERE-clause.
    * PL/CUDA function must work with single-thread per invocation, with no extra buffer requirements.
* Basic PostGIS support
    * It allows to off-load geolocational analytics to GPU. We will support very limited number of, but frequently used, PostGIS functions on GPU.
* NVMe-over-Fabric support
    * Enhancement of Linux kernel driver side
* OnSSD row2column conversion
    * Enhancement based on intelligent SSD which can implement custom logic on the device.
    * It converts row-format of PostgreSQL to columnar-format on SSD device, prior to the PCIe packet transfer from NVMe controller to host/GPU memory.
    * It allows to minimize the bandwidth consumption over PCIe bus, and pull out maximum performance of GPU's device memory because of coalesced memory access pattern.
* cuPy data format support at gstore_fdw
    * gstore_fdw already supports to export its device memory for third party applications. This enhancement intends to exchange data frames among deep-learning framework implemented with Python.
* gstore_fdw as source of GpuScan/GpuJoin/GpuPreAgg
    * even though it has limited capacity, can offer the fastest storage for GPU computing.
* Deployment on Cloud environment
    * Likely, integration with CitusDB is needed for scaling-out.
    * Storage based on columnar-cache, or NVMe-over-Fabric if available.
    * Pre-configured virtual-machine images.
* GPU device function with returns varlena type
    * An infrastructure feature to off-load SQL functions with returns variable-length datum.
* MVCC support on device side
    * Now we have no MVCC support in the device code, so all the visibility checks must be applied on the host code.
    * If we don't need visibility-map, we can apply SSD-to-GPU Direct SQL Execution for hot data.
* Compression support of in-memory columnar cache
    * It needs reliable decompression code which support GPU-parallel execution.
    * Serial decompression logic is also available, but concern for its performance.
* Semi-/Anti-Join support
    * Unless these special JOIN support, it is hard to achieve higher performance on TPC-H/DBT-3 workloads.
* Fully utilization of managed device memory
    * It eventually solves device memory starvation problem on inner-hash table. Needs an enhancement of CUDA by NVIDIA.
* Binary Library linkage
    * CUDA9.x NVRTC looks to us longer time for code build. Currently, we build cuda_xxxx.h code from the source, thus, it may take extra code optimization for static code.
* Incremental improvement
    * Usability, Quality, Performance, ...
* ...and any ideas?

## Features we already support
* In-memory Columnar Cache (v2.0)
* Based on PostgreSQL v9.6 (v2.0)
    * CPU+GPU Hybrid Parallelism (done)
    * Support of the new planner structure (done)
* Support of PostgreSQL v10 (v2.0)
* SSD-to-GPU Direct SQL Execution (v2.0)
* GpuPreAgg + GpuJoin + GpuScan combined kernel (v2.0)
* Utilization of demand paging on GPU device memory (v2.0)
* FDW of persistent GPU device memory (v2.0)

## Features we shall not support
* OpenCL support
    * Former version of PG-Strom once tried to use OpenCL as an infrastructure of GPU devices. However, software quality of device driver by some vendors is not sufficient. It was hard to maintain kernel code that is workable on multiple vendors/devices, even though people expect application will work any GPU devices.
    * Time lag of edge features getting available, like dynamic parallelism, unified virtual memory and so on.
    * I want to forget the nightmare when I debugged the OpenCL code.
* Scale-out parallel
    * PG-Strom is designed to an extension of PostgreSQL, so it allows cooperation with other solutions; including scale-out parallel query execution, like CitusDB. So, we don't develop scale-out solution by ourself.
* Other RDBMS support
    * Any RDBMS will be eventually replaced by PostgreSQL. :-)
    * Theoretically, it is possible to implement equivalent features for Oracle, MySQL, SQL Server, and so on. However, PG-Strom's internal structure and interface to interact with core RDBMS fully depend on PostgreSQL internals. Probably, it is hard to maintain the code.

# Metadata
- Author: KaiGai Kohei <kaigai@heterodb.com>, tw:@kkaigai
- Initial Date: 18-Jan-2018
- Update Date: 18-Apr-2018