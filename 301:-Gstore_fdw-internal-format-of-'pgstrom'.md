# Summary

This note introduces the internal format of Gstore_fdw when `format` option has `pgstrom`.
It is identical with in-kernel buffer format of `KDS_FORMAT_COLUMN`; which is used for in-memory columnar cache.

# Description

The `pgstrom` format has its own header section which includes metadata of the relation and columns at head of the data block, than column oriented data blocks follows for each columns.

<img src="./images/301_kds_column_layout.png" width="640">





The `pgstrom` format has its own header section which includes metadata of columns.
The related data structures are defined at `cuda_common.h` as follows.

```
typedef struct {
    size_t          length;     /* length of this data-store */
    cl_uint         nitems;     /* number of rows in this store */
    cl_uint         usage;      /* usage of this data-store */
    cl_uint         nrooms;     /* number of available rows in this store */
    cl_uint         ncols;      /* number of columns in this store */
    cl_char         format;     /* one of KDS_FORMAT_* above */
    cl_char         has_notbyval; /* true, if any of column is !attbyval */
    cl_char         tdhasoid;   /* copy of TupleDesc.tdhasoid */
    cl_uint         tdtypeid;   /* copy of TupleDesc.tdtypeid */
    cl_int          tdtypmod;   /* copy of TupleDesc.tdtypmod */
    cl_uint         table_oid;  /* OID of the table (only if GpuScan) */
    cl_uint         nslots;     /* width of hash-slot (only HASH format) */
    cl_uint         hash_min;   /* minimum hash-value (only HASH format) */
    cl_uint         hash_max;   /* maximum hash-value (only HASH format) */
    cl_uint         nrows_per_block; /* average number of rows per
                                      * PostgreSQL block (only BLOCK format) */
    kern_colmeta    colmeta[FLEXIBLE_ARRAY_MEMBER]; /* metadata of columns */
} kern_data_store;
```
The `colmeta` array on the tail of `kern_data_store` contains the following properties for each column. This array has `ncols` items.

```
typedef struct {
    /* true, if column is held by value. Elsewhere, a reference */
    cl_char         attbyval;
    /* alignment; 1,2,4 or 8, not characters in pg_attribute */
    cl_char         attalign;
    /* length of attribute */
    cl_short        attlen;
    /* attribute number */
    cl_short        attnum;
    /* offset of attribute location, if deterministic */
    cl_short        attcacheoff;
    /* oid of the SQL data type */
    cl_uint         atttypid;
    /* typmod of the SQL data type */
    cl_int          atttypmod;
    /* (only column) offset to the values array; that is always aligned by
     * MAXALIGN(). For large KDS >4GB, va_offset shall be used with 3bits-
     * shift to represents up to 32GB. */
    cl_uint         va_offset;
    /* (only column) total size of varlena body or NULL bitmap if attbyval;
     * because of the same reason, extra_sz shall be used with 3bits shift. */
    cl_uint         extra_sz;
} kern_colmeta;
```






# Metadata
- Author: KaiGai Kohei kaigai@heterodb.com
- Initial Date: 04-Apr-2018
- Software version: PG-Strom v2.0
