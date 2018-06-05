# Summary

This note introduces the list of our features requests for NVIDIA, and why.
The latest CUDA Toolkit still have missing features which can make PG-Strom implementation more graceful and less restrictions.

# Description

## IPC capability for managed memory

CUDA driver API supports to exchange GPU device memory inter-processes, using `cuIpcGetMemHandle` and `cuIpcOpenMemHandle `. It is **potentially** very valuable when multiple background workers of PostgreSQL refers shared data structures.
However, these APIs support only device memory region acquired by `cuMemAlloc()`, but does not support managed device memory acquired by `cuMemAllocManaged`.

`cuMemAlloc()` immediately allocates GPU device memory with physical page frames, and returns its device memory address which is independent from the host memory space.
On the other hands, `cuMemAllocManaged()` acquires a unified virtual address space of GPU device memory when it is called, then physical page frames shall be allocated on the demand (if Pascal/Volta).

One major advantage of the managed device memory is unified virtual address between host and device.
However, it is not significant for our usage. A careful programming can handle differences in address space.
From the standpoint of database workloads, demand paging is a highly significant and helpful feature for the task we cannot preliminary predict its result-buffer size, or size of data-set is obviously larger than GPU device memory.

For example, we cannot know how many aggregation-groups are generated prior to execution of `GROUP BY` workloads (even though optimizer **estimates** number of groups; but often incorrect x10-x1000 times large), so it needs enough margin more than necessity. The managed device memory is suitable for this kind of usage because demand paging allocates the least required physical device pages.

Our problem is that the latest CUDA Toolkit still does not support IPC functionality (`cuIpcGetMemHandle` and `cuIpcOpenMemHandle`) for managed device memory. It prevents us to utilize the demand paging feature on some shared (by multiple PostgreSQL processes) buffers, like:

* Inner-buffer of GpuJoin
* Final-buffer of GpuPreAgg
* Backend storage of Gstore_fdw
* In-memory columnar cache storage 


 So, even if we cannot predicate actually required memory size by the workload, managed device memory allows to consume minimum physical device pages.
Usually, it is hard to predict the result size for most of SQL workloads. So, demand-paging capability by the managed memory is quite helpful for PG-Strom.

Since IPC related stuff does not support managed memory, our implementation must use the second best.
* Inner-buffer of GpuJoin
    * Allocates the buffer by `cuMemAlloc()`, then it is shared by all the concurrent background workers.
    * Of course, inner-buffer cannot be larger than GPU device memory.
* Final-buffer of GpuPreAgg
    * Allocates the buffer by `cuMemAllocManaged()`, so each background workers will have duplicated buffer.
    * Result must be generated for each background workers, so larger device memory consumption is expected.
* Backend storage of Gstore_fdw
    * Allocates the buffer by `cuMemAlloc()`, then it is shared by all the PostgreSQL processes.
* In-memory columnar cache storage
    * Give up to pin the columnar cache on the managed device memory.
    * CPU copies the in-memory columnar cache once, for each invocation.

It is a significant milestone for PG-Strom, and we strongly hope that IPC functionality supports managed device memory also.

## Dynamic parallelism support on MPS

Multi-Process Service (MPS) allows to share a CUDA context with multiple processes.
It reduces the minimum resource consumption by the driver and also reduces the overhead for context switch.
So, use of MPS makes much sense for PG-Strom which needs to accept unpredictable number of clients concurrently.

However, the current version of MPS has a significant restriction for GPU kernels which internally use dynamic parallelism.
The [MPS document](https://docs.nvidia.com/deploy/mps/index.html#topic_3_3_2) says:
> Dynamic parallelism is not supported. CUDA module load will fail if the module uses dynamic parallelism features.

PG-Strom currently does not use dynamic GPU kernel invocation, however, GpuPreAgg kernel includes `cudaDeviceSynchronize()` to synchronize other concurrent kernels. MPS considers use of `cudaDeviceSynchronize()` is a form of dynamic parallelism. So, `cuModuleLoadData` returns `CUDA_ERROR_NOT_SUPPORTED`.

So, even though we know MPS makes sense for PG-Strom, we have to recommend users to disable MPS.

NVIDIA's developer also mentioned about this topic in the [developer blog: Inside Volta](https://devblogs.nvidia.com/inside-volta/#comment-3304407376), and he said this functionality should be supportable on Volta MPS in the future.

Also see, https://docs.nvidia.com/deploy/mps/index.html

# Status updates


# Metadata
* Author: KaiGai Kohei kaigai@heterodb.com
* Initial Date: 04-Jun-2018
* Software version: PG-Strom v2.0