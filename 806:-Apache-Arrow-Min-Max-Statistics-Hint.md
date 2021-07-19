# Overview of Apache Arrow min/max statistics

The latest `pg2arrow` and `arrow_fdw` of PG-Strom supports to embed min/max values of fields for each record-batch.
This statistics performs as a hint, when we scan the Apache Arrow file, to skip record-batches that contains no rows to the given condition clause.

Its typical use case is time series log-data processing because its workloads are likely INSERT-only (suitable to Apache Arrow), and neighbor rows tend to have similar values. Its basic idea was come from [BRIN Indexes (Block Range Index)](https://www.postgresql.org/docs/current/brin-intro.html) of PostgreSQL.

This min/max statistics are embedded in Apache Arrow files using `custrom_metadata[]` array of Field, so it never breaks any data portability of the files.

# How to perform


# How to embed the min/max statistics

## by pg2arrow



# How Arrow_Fdw leverage the min/max statistics




This note introduces the benefit of  hint for time-series data-set, and how to embed and leverage the statistics hint.


![Metadata Internal Layout](images/806_arrow_stats_metadata.png)


![Amount of I/O](images/806_arrow_stats_iosize.png)