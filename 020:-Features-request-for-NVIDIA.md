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

### NVIDIA required more detailed use-case

> Hi Kohei,
> Thank you for reporting.
> Engineering team is looking into this. And they want to know more about your use-case - could you elaborate on why you need the cudaDeviceSynchronize, what you believe it achieves. Perhaps we can suggest an alternative in the meantime.

We gave more detailed explanation why `cudaDeviceSynchronize()` is needed for GpuPreAgg, as follows.
***
Hello Liam,

Let me introduce our use case that touches the restriction of MPS.

Our GPU version of GROUP BY is implemented based on hash-algorithm.
Each streaming-multiprocessor (SM) independently read the source buffer
to fetch records. Then, it extracts the grouping-key from the records,
and lookups the hash-table to get location on the final-reduction buffer.

Due to the nature of SQL workloads, we cannot estimate accurate number of
the groups prior to execution. It often grows more than the estimation
based on the statistical method.
In this case, we have to expand the hash-table on demand to fit larger
number of groups.

One of the working SMs may pick up the task for hash-table expansion
if number of the remaining hash-slot becomes less than threshold.
Once a certain SM tries to expand the hash-table, other concurrent SMs
shall not touch hash-table during the expansion.

We use shared-exclusive lock mechanism. Multiple SMs can take shared lock,
on the other hands, only one SM can take exclusive lock concurrently.
When a SM tries to acquire the exclusive lock, it needs to wait for
completion of the concurrent SMs which already takes shared-lock.

https://github.com/heterodb/pg-strom/blob/master/src/cuda_gpupreagg.h#L935

I expect busy wait is not suitable here, because multiple thread-blocks
can alive on same SM. If one thread-block tries busy-loop to get exclusive-
lock and the other deactivated thread-block already holds shared-lock,
this SM simply goes into the dead-locking.
So, I believe we have to put a heavy global synchronization here to ensure
deactivated thread-blocks exit from the critical section.

If busy-loop is sufficient at Pascal/Volta models, of course, we don't need
cudaDeviceSynchronize() here. It is a corner case situation, and we cannot
find documentation which introduces the behavior of thread scheduling when
multiple thread-blocks are active on a certain SM.

Thanks,

### Status updates
* 5-Jun-2018 : Report "Dynamic parallelism support on MPS" to NVIDIA's bug tracker
* 8-Jun-2018: Open a thread in NVIDIA developer forum: [[THREAD]](https://devtalk.nvidia.com/default/topic/1036372/)
* 20-Jun-2018: NVIDIA required more detailed use-case.

# Metadata
* Author: KaiGai Kohei kaigai@heterodb.com
* Initial Date: 04-Jun-2018
* Software version: PG-Strom v2.0