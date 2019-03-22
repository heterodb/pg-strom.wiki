# Summary

This note introduces FAQ (frequently asked questions) related to system setup and administration.

# Description

## Why Maxwell/Kepler GPUs are not supported?

Pascal model newly supports the feature of demand paging which allocates physical page frame on run-time, like as modern operating system doing. It enables to consume the least amount of device memory, thus provides a significant improvement for the database workloads.
Even though we estimates number of result rows for SCAN, JOIN and GROUP BY during query optimization, basically, we cannot know the exact result size unless query is not executed actually. On the other hands, we have to allocate device memory for result buffer prior to launch of GPU kernel when we run these workloads on GPU. It may be able to allocate device memory based on the estimation and some margins, but not perfect. Result size may be often larger than the estimation with margin, and large margin will increase the dead space where other concurrent jobs could use.
Once we utilize the demand paging feature of Pascal or later, implementation becomes much much simpler. Even if we reserved very large memory address space, it does not consume physical device memory immediately. The device memory shall be assigned according to growth of consumption of the result buffer.
So, PG-Strom is now designed to rely on the demand paging feature entirely. It is not an easy job to support the older architecture, and we have no plan to support them again.

# Metadata
- Author: KaiGai Kohei kaigai@heterodb.com
- Initial Date: 12-Apr-2018
- Software version: PG-Strom v2.0
