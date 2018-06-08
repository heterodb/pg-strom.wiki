# Summary

This note introduces the list of our features requests for NVIDIA, and why.
The latest CUDA Toolkit still have missing features which can make PG-Strom implementation more graceful and less restrictions.

# Description

## IPC capability for managed memory

CUDA driver API supports to exchange GPU device memory inter-processes, using `cuIpcGetMemHandle` and `cuIpcOpenMemHandle `. It is **potentially** very valuable when multiple background workers of PostgreSQL refers shared data structures.
However, these APIs support only device memory region acquired by `cuMemAlloc()`, but does not support managed device memory acquired by `cuMemAllocManaged`.

`cuMemAlloc()` immediately allocates GPU device memory with physical page frames.
On the other hands, `cuMemAllocManaged()` acquires a unified virtual address space of GPU device memory when it is called, then physical page frames shall be allocated on the demand (if Pascal/Volta).

One major advantage of the managed device memory is unified virtual address between host and device.
However, it is not significant for our usage. A careful programming can handle differences in address space.
The demand-paging is a highly significant and helpful feature for database workloads, because we cannot preliminary predict its result-buffer size, or its size of data-set is obviously larger than GPU device memory.

For example, we cannot know how many aggregation-groups are generated before execution of `GROUP BY` workloads (even though optimizer **estimates** number of groups; but often incorrect), so it needs enough margin more than necessity. The managed device memory is suitable for this kind of usage because demand paging allocates the least required physical device pages.

Our problem is that the latest CUDA Toolkit still does not support IPC functionality (`cuIpcGetMemHandle` and `cuIpcOpenMemHandle`) for managed device memory. It prevents us to utilize the demand paging feature on some shared buffers by multiple PostgreSQL processes, like:

* Inner-buffer of GpuJoin
    * Now we use `cuMemAlloc()` to share the buffer for background workers, thus smaller side (inner) cannot be larger than GPU's device memory size.
* Final-buffer of GpuPreAgg
    * Now we use `cuMemAllocManaged()` and gave up to shared the result buffer of `GROUP BY`. It is fundamentally redundant because we have individual result-buffer for each background worker.
* Backend storage of Gstore_fdw
    * Now we use `cuMemAlloc()` to share the on-GPU memory store, thus in-database analytics/machine-learning cannot handle data-set larger than GPU device memory.
* In-memory columnar cache storage 
    * Now we use host memory to cache the database, and CPU copies the cache from host memory to unified memory on the execution time. If we could share the managed device memory with multiple background workers, we can implement the in-memory columnar cache with zero-copy by CPU.

Due to the technical reason, IPC capability for managed memory is very valuable and desired feature.

Please note that unified-addressing is not a significant feature for us. Even if `cuIpcOpenMemHandle` returns a different address from the owner process, it is still valuable and makes sense.

### Status updates

* 5-Jun-2018 : Report "IPC capability for managed memory" to NVIDIA's bug tracker
* 8-Jun-2018: Open a thread in NVIDIA developer forum: [[THREAD]](https://devtalk.nvidia.com/default/topic/1036370/)

## Dynamic parallelism support on MPS

Multi-Process Service (MPS) allows to share a CUDA context with multiple processes.
It reduces the minimum resource consumption by the driver and also reduces the overhead for context switch.
So, use of MPS makes much sense for PG-Strom which needs to accept unpredictable number of clients concurrently.

However, the current version of MPS has a significant restriction for GPU kernels which internally use dynamic parallelism.
The [MPS document](https://docs.nvidia.com/deploy/mps/index.html#topic_3_3_2) says:
> Dynamic parallelism is not supported. CUDA module load will fail if the module uses dynamic parallelism features.

PG-Strom currently does not use dynamic GPU kernel invocation, however, GpuPreAgg kernel includes `cudaDeviceSynchronize()` to synchronize other concurrent kernels. MPS considers use of `cudaDeviceSynchronize()` is a form of dynamic parallelism. So, `cuModuleLoadData` returns `CUDA_ERROR_NOT_SUPPORTED`.

Thus, although we know MPS makes sense for PG-Strom, we have to recommend users to disable MPS.

NVIDIA's developer also mentioned about this topic in the [developer blog: Inside Volta](https://devblogs.nvidia.com/inside-volta/#comment-3304407376), and he said this functionality should be supportable on Volta MPS in the future.

### Status updates
* 5-Jun-2018 : Report "Dynamic parallelism support on MPS" to NVIDIA's bug tracker
* 8-Jun-2018: Open a thread in NVIDIA developer forum: [[THREAD]](https://devtalk.nvidia.com/default/topic/1036372/)

# Metadata
* Author: KaiGai Kohei kaigai@heterodb.com
* Initial Date: 04-Jun-2018
* Software version: PG-Strom v2.0