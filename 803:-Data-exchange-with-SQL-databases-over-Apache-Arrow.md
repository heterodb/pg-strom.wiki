# Summary

This note introduces the features of PG-Strom for data exchange with SQL databases (transactional systems) over Apache Arrow format files. `pg2arrow` and `mysql2arrow` are utility commands to dump/append database contents in Apache Arrow format. `arrow_fdw` is a foreign-data-wrapper (FDW) of PostgreSQL for direct read of Apache Arrow files on the filesystem.
Unlike traditional dump & restore process, it does not need time-consuming data importing process onto the analytic databases.

# Overview

![System Overvoew](images/803_sqldb2arrow_overview.png)

PG-Strom also distributes several utility commands. `pg2arrow` and `mysql2arrow` enables to write out query results (database contents) to files in Apache Arrow format, or append it on the existing Apache Arrow files.
As literal, `pg2arrow` is designed for PostgreSQL, and `mysql2arrow` is for MySQL.

[Apache Arrow](https://arrow.apache.org/) is a columnar data format designed for structured data; like tables in RDBMS.
It optimizes I/O bandwidth consumption over the storage bus and pulls out maximum performance of GPU's memory access.
Various kind of software already supports Apache Arrow as a portable and efficient data exchange format.

Once database contents are saved as Apache Arrow files, `arrow_fdw` allows to map these files as foreign tables. It supports to scan the Apache Arrow files as if it is normal PostgreSQL tables. Note that this step is much faster than traditional data importing using `INSERT` or `COPY FROM`, because `arrow_fdw` never makes copy of the referenced files. It just maps Apache Arrow files onto particular foreign tables, and read them directly.


## PostgreSQL --> Apache Arrow (pg2arrow)


## MySQL --> Apache Arrow (mysql2arrow)


## Arrow_Fdw



# Metadata

Author: KaiGai Kohei kaigai@heterodb.com
Last update: 23-Mar-2020
Software version: PG-Strom v2.3
