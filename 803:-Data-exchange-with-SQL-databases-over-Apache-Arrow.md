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

`pg2arrow` is a utility command to dump PostgreSQL contents as Apache Arrow files.
Below is the simplest example to dump the table `table0` in the database `postgres` to `/path/to/file0.arrow`.
```
$ pg2arrow -d postgres -c 'SELECT * FROM table0' -o /path/to/file0.arrow
```

You can supply more complicated query according to the `-c` option.
This example tries to cast `id` to `bigint`, and fetch 8 charactors from the head of `x`.
```
$ pg2arrow -d postgres -c 'SELECT id::bigint,substring(x from 1 for 8) FROM table0' -o /dev/shm/file0.arrow
```

Not only creation of a new file, you can expand an existing Apache Arrow file using `--append` instead of `-o` option.
In this case, the supplied query by `-c` option must be compatible to the schema definitions of the target file.
```
$ pg2arrow -d postgres -c 'SELECT * FROM table0' --append /path/to/file0.arrow
```

Below is the options of `pg2arrow`. Database connection parameters follows usual PostgreSQL commands like `psql`.
A debug option `--dump` is useful for developers to print out schema definition and data layout of the Apache Arrow file in human readable format.
```
$ pg2arrow --help
Usage:
  pg2arrow [OPTION] [database] [username]

General options:
  -d, --dbname=DBNAME   Database name to connect to
  -c, --command=COMMAND SQL command to run
  -t, --table=TABLENAME Table name to be dumped
      (-c and -t are exclusive, either of them must be given)
  -o, --output=FILENAME result file in Apache Arrow format
      --append=FILENAME result Apache Arrow file to be appended
      (--output and --append are exclusive. If neither of them
       are given, it creates a temporary file.)

Arrow format options:
  -s, --segment-size=SIZE size of record batch for each

Connection options:
  -h, --host=HOSTNAME  database server host
  -p, --port=PORT      database server port
  -u, --user=USERNAME  database user name
  -w, --no-password    never prompt for password
  -W, --password       force password prompt

Other options:
      --dump=FILENAME  dump information of arrow file
      --progress       shows progress of the job
      --set=NAME:VALUE config option to set before SQL execution
      --help           shows this message

Report bugs to <pgstrom@heterodb.com>.
```


## MySQL --> Apache Arrow (mysql2arrow)





## (Appendix) How `--append` mode works




## Arrow_Fdw



# Metadata

Author: KaiGai Kohei kaigai@heterodb.com
Last update: 23-Mar-2020
Software version: PG-Strom v2.3
