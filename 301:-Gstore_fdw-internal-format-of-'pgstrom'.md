# Summary

This note introduces the internal format of Gstore_fdw when `format` option has `pgstrom`.
It is identical with in-kernel buffer format of `KDS_FORMAT_COLUMN`; which is used for in-memory columnar cache.

# Description

The `pgstrom` format has its own header section which includes metadata of the relation and columns at head of the preserved memory region, than column oriented data blocks follows for each columns.

Each data blocks are either a simple array of fixed-length values or a pair of an array of index and variable-length data buffer, according to the data type you specified at `CREATE FOREIGN TABLE` command.

<img src="./images/301_kds_column_layout.png" width="512">

Once PL/CUDA function is invoked with `reggstore` type argument, it is delivered as pointer of the preserved memory region that is specified by `OID` or foreign table name.

## Data Format

Header of `pgstrom` format is `kern_data_store` structure declared at `cuda_common.h` as follows.
It is also used for other portion of PG-Strom, some fields don't make sense for gstore_fdw.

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
Most of these fields are initialized according to the type definition information of PostgreSQL.
One point you have to pay attention is `attalign`. It has expected alignment boundary in numeric value (1,2,4 or 8), unlike PostgreSQL that has `attalign` in symbolic values. 

Significant values for `pgstrom` format of Gstore_fdw are `va_offset` and `extra_sz`.

`va_offset` indicates the location of the data block for each column from head of the preserved memory region.
You have to shift va_offset by 3bits left prior to adding the index.
It is a small optimization to save the offset in 32bit value, but no need to represent more than 32GB by 64bit offset.
Data blocks are always aligned to 64bit boundary, so least 3bit of the offset value should be always zero. So, we saves the offset value shift by 3bit right as `va_offset`.

`extra_sz` tells extra buffer size next to the simple array. What it means depends on the data type - whether it is fixed-length or variable length.

If column has fixed-length value, the data block begins by a simple array of the values. If `extra_sz > 0`, this block may contain NULL, and extra area is NULL-bitmap.

If column has variable-length values, the data block begins by a simple array of the offset to the extra area. This index is 32bit from **head of the data blocks** (not head of the preserved memory region!) to the extra area which contains variable length values. Like `va_offset`, you have to shift the offset by 3bit left. If offset value is zero, it means NULL.

In case when multiple-rows contains identical variable-length values, they shares same extra buffer region, thus, dictionary-based compression is built-in as a nature of this format.

## Service Routine

The above data format may be changed in the future version.
So, we recommend to use the data access routine below:
```
STATIC_INLINE(void *)
kern_get_datum(kern_data_store *kds, cl_uint colidx, cl_uint rowidx)
```
It returns data pointer of the specified column and row by the `colidx` and `rowidx` on the given `kds` data store.
It may return NULL, if specified value is NULL.

You can fetch values of the data store as follows:

It is an example to fetch 3rd-column and 5th-column of the data store as floating-point values, and add them.
```
  void     *addr_x = NULL;
  void     *addr_y = NULL;
  cl_float  retval;
  cl_bool   isnull;

  if (get_global_id() < kds->nitems)
  {
    addr_x = kern_get_datum(kds, 2, get_global_id());
    addr_y = kern_get_datum(kds, 4, get_global_id());
  }
  if (addr_x && addr_y)
  {
    retval = *((cl_float *)addr_x) + *((cl_float *)addr_y);
    isnull = false;
  }
  else
    isnull = true;
```

# Metadata
- Author: KaiGai Kohei kaigai@heterodb.com
- Initial Date: 04-Apr-2018
- Software version: PG-Strom v2.0
