# Summary
This note introduces the brief features list and schedule that PG-Strom development team plans to implement in the near future.

# Description
## v2.0 - (target: End of Mar-2018)

* Planned feature freeze Mid of Jan-2018.
* In-memory Columnar Cache (done)
    * It allows to cache PostgreSQL blocks on memory with conversion to columnar-format; for reduction of data transfer to GPU device, and for optimization of memory bus of GPU devices.
* Test cases (in progress)
* RPM towards PGDG community package (done)
* Documentation update (in progress)
* CUDA Infrastructure Renew (done)
    * New GpuContext infrastructure (done)
        * Use of sync methods + worker threads, instead of CUDA async methods. It makes error handling and retry cases much simpler, and also make resource consumption under the control.
    * Update of GpuScan (done)
    * Update of GpuJoin (done)
    * Update of GpuPreAgg (done)
* Based on PostgreSQL v9.6 (done)
    * CPU+GPU Hybrid Parallelism (done)
    * Support of the new planner structure (done)
* Support of PostgreSQL v10 (done)
* SSD-to-GPU Direct SQL Execution (done)
    * Cooperation with nvme-strom kernel module enables P2P DMA of SSD blocks to GPU RAM, then PG-Strom runs SQL workloads on GPU as usual. It pulls out almost wired performance of NVMe-SSD
* GpuPreAgg + GpuJoin + GpuScan combined kernel (done)
* Utilization of demand paging on GPU device memory (done)
    * Minimum required CC raised to 6.0 (Pascal) from 3.5
* FDW of persistent GPU device memory (done)
* Incremental improvements

## Post-v2.0 Features (Since Apr-2018)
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
* Fully utilization of managed device memory
    * It eventually solves device memory starvation problem on inner-hash table. Needs an enhancement of CUDA by NVIDIA.
* Incremental improvement
    * Usability, Quality, Performance, ...
* ...and any ideas?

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
- Update Date: 18-Jan-2018