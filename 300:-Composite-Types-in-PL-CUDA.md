# Summary

This note introduces the way to use composite types of PostgreSQL for arguments or return value of PL/CUDA functions.
The composite types have identical format with generic heaptuple, and represented as varlena datum. So, PL/CUDA GPU kernel has to extract a tuple once according to the type definition, to reference individual sub-field of composite types.


# Description

If PL/CUDA function uses composite types for arguments or result type, PL/CUDA runtime copies the type definition information and capsules them as GPU kernel invocation parameters; that allows GPU kernel to reference.
```pg_lookup_composite_typedesc(cl_uint type_oid)``` returns the type definition information below, towards the supplied type OID.

```
typedef struct
{
    cl_uint         vl_len_;    /* varlena header */
    cl_uint         type_oid;   /* oid of the composite type */
    cl_int          nattrs;     /* number of attributes */
    cl_int          __padding__;/* for alignment */
    kern_colmeta    colmeta[FLEXIBLE_ARRAY_MEMBER];
} pg_composite_typedesc;
```
The GPU kernel control structure of PL/CUDA (```kern_plcuda```) keeps type OIDs. Its ```retmeta``` field (```kern_colmeta``` structure) has type definition of the result value, and ```argmeta[]``` array also has type definition of the individual arguments.
```
typedef struct
{
       :
    cl_int          nargs;
    kern_colmeta    retmeta;    /* result data type */
    kern_colmeta    argmeta[FLEXIBLE_ARRAY_MEMBER]; /* argument's data types */
} kern_plcuda;
```

The GPU kernel internal API ```deform_kern_heaptuple()``` allows to extract a record in generic heaptuple format into a pair of values[] / isnull[] array. On the other hands, ```form_kern_composite_type()``` also allows to construct a record of the composite type according to the type definition information.

## Example

We show a complete example to handle composite types using PL/CUDA function.

As a preparation, we define 3 composite types; ```comp_a```,```comp_b```, and ```comp_r```. The ```comp_b``` includes ```comp_a``` as a sub-field.

```
=# CREATE TYPE comp_a AS (a int, b text, c int);
CREATE TYPE
=# CREATE TYPE comp_b AS (x int, y comp_a, z float);
CREATE TYPE
=# CREATE TYPE comp_r AS (c int, b text, z float);
CREATE TYPE
```
Definition of the PL/CUDA function below receives an ```comp_b``` type argument, then extracts the field ```c```, ```b```, and ```z``` and returns them as ```comp_r``` type object.

```
CREATE OR REPLACE FUNCTION comp_test(comp_b)
RETURNS comp_r
AS $$
#plcuda_begin
kern_parambuf *kparams = kcxt->kparams;
pg_composite_typedesc *ctdesc_a;
pg_composite_typedesc *ctdesc_b;
pg_composite_typedesc *ctdesc_r;
cl_uint   type_oid;
Datum     values_a[3];
Datum     values_b[3];
Datum     values_r[3];
cl_bool   isnull_a[3];
cl_bool   isnull_b[3];
cl_bool   isnull_r[3];
cl_char   buffer[256] __attribute__ ((aligned(8)));

if (arg1.isnull)
    return;

/* extract comp_b type argument */
type_oid = kplcuda->argmeta[0].atttypid;
ctdesc_b = pg_lookup_composite_typedesc(kparams, type_oid);
deform_kern_heaptuple(ctdesc_b->nattrs,
                      ctdesc_b->colmeta,
                      (HeapTupleHeaderData *)arg1.value,
                      values_b,
                      isnull_b);

/* pulls type definition of the comp_a sub-type */
type_oid = ctdesc_b->colmeta[1].atttypid;
ctdesc_a = pg_lookup_composite_typedesc(kparams, type_oid);

/* ensure 64bit alignment */
memcpy(buffer + VARHDRSZ, VARDATA_ANY(values_b[1]), VARSIZE_ANY(values_b[1]));
SET_VARSIZE(buffer, VARSIZE_ANY(values_b[1]));
deform_kern_heaptuple(ctdesc_a->nattrs,
                      ctdesc_a->colmeta,
                      (HeapTupleHeaderData *)buffer,
                      values_a,
                      isnull_a);

/* setup result */
isnull_r[0] = isnull_a[2];
isnull_r[1] = isnull_a[1];
isnull_r[2] = isnull_b[2];
values_r[0] = values_a[2];
values_r[1] = values_a[1];
values_r[2] = values_b[2];
type_oid = kplcuda->retmeta.atttypid;
ctdesc_r = pg_lookup_composite_typedesc(kparams, type_oid);
form_kern_composite_type(retval->value,
                         &kplcuda->retmeta,
                         ctdesc_r->nattrs,
                         ctdesc_r->colmeta,
                         values_r,
                         isnull_r);
retval->isnull = false;

#plcuda_end
$$ LANGUAGE 'plcuda';
```
The first ```deform_kern_heaptuple()``` extracts the ```comp_b``` composite type which is supplied as the argument.
It allows to access each field of the ```comp_b``` type, however, the second field which is ```comp_a``` composite type is not extracted yet.

Next, it pulls out OID of the ```comp_a``` composite type from the type definition information of ```comp_b```, to lookup type definition information of the ```comp_a```. It assumes developer knows the second field of ```comp_b``` is also composite type.

In a similar way, it extracts ```comp_a``` composite type using ```deform_kern_heaptuple()```, however, what we have to pay attention here is alignment of the ```comp_a``` composite type datum.
Even though PL/CUDA ensures to align its arguments on the 64bit boundary, here is no guarantee of data alignment for the embedded composite type within other composite type. You once need to copy the sub-field onto another buffer that is appropriately aligned to avoid _misaligned access error_ on GPU.

Last, it stores the values to be extracted onto the pair of values[] / isnull[] array, then build a varlena datum of the composite type using ```form_kern_composite_type()```.

Below is the execution result. PL/CUDA function successfully extract the fields capsuled within composite types.
```
=# CREATE TABLE comp_test (id int, val comp_b);
CREATE TABLE
=# INSERT INTO comp_test VALUES (1, ROW(10,ROW(11,'capybara',22),3.14));
INSERT 0 1
=# SELECT id, comp_test(val) from comp_test ;
 id |     comp_test
----+--------------------
  1 | (22,capybara,3.14)
(1 row)
```

# Metadata
- Author: KaiGai Kohei <kaigai@heterodb.com>
- Initial Date: 18-Jan-2018
- Software version: PG-Strom v2.0
