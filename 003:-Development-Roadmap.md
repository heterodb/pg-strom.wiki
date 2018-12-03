# Summary
This note introduces the brief features list and schedule that PG-Strom development team plans to implement in the near future.

# Description

## Top-5 priority feature
* Gstore_Fdw as source of queries
* NVMe-over-Fabric support
* Arrow_fdw support
* Deployment on Cloud environment
* PostgreSQL Upstream Works

## Idea of New Features
* PostgreSQL Upstream Works
    * Join-pushdown to partition table
    * Alternative of visibility map for zheap table
* PostgreSQL v11 support (almost done)
    * TODO: add support of ALTER TABLE ADD COLUMN DEFAULT
    * TODO: partition pruning on execution stage
* Basic PostGIS support
    * It allows to off-load geolocational analytics to GPU. We will support very limited number of, but frequently used, PostGIS functions on GPU.
    * TODO: Find out an early adopter user who can provide the workload and dataset.
* NVMe-over-Fabric support (almost done)
* Arrow_fdw support
    * A FDW which maps Apache Arrow file as if database table.
    * GPU kernels understand the format, and SSD-to-GPU Direct SQL is supported if files are on NVME-SSD.
* Gstore_Fdw as source of queries (WIP)
    * Even though it has limited capacity, it can offer the fastest storage for GPU computing.
    * GpuSort makes sense on Gstore_Fdw only, because we can guarantee all the data is loaded on GPU RAM.
    * GpuSort may be a killer feature for (simple) window function.
* Deployment on Cloud environment
    * Microsoft Azure is the first choice, because relatively large host RAM on GPU instance. (GPU:RAM ratio is 1:112GB)
    * Tokyo region will support NCv3 instance type at 2019-1Q.
    * Cloud deployment is mostly analytics intensive, not log-processing, because no cloud provider support NVME-SSD and GPU together.
* MVCC support on device side
    * Now we have no MVCC support in the device code, so all the visibility checks must be applied on the host code.
    * If we don't need visibility-map, we can apply SSD-to-GPU Direct SQL Execution for hot data.
* Semi-/Anti-Join support
    * Unless these special JOIN support, it is hard to achieve higher performance on TPC-H/DBT-3 workloads.
* PL/CUDA Binary
    * It allows deployment binary implementation of PL/CUDA function. Probably, make sense for 3rd party who provide their own solution.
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
* BRIN Index Support (v2.0)
* Device functions which return varlena value (v2.1)
* cuPy data format support at gstore_fdw (v2.1)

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
- Update Date: 03-Dec-2018