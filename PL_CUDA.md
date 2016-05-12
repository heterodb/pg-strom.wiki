Brief design memo for pl/CUDA.

definition:
```
CREATE FUNCTION my_func(matrix, matrix) RETURNS vectore AS
$$
#plcuda_declare
(any forward declarations; optional)
#plcuda_begin
(body of the function)
#plcuda_end
$$ LANGUAGE 'plcuda';
```
In CUDA kernel, it shall be extracted to:

```
(any forward declaration)

STATIC_FUNCTION(pg_matrix_t)
plfn_<schema name>_<function name>(kern_context *kcxt, pg_matrix_t arg1, pg_matrix_t arg2)
{
(body of the function)
}
```
Some additional directives shall be given:

``#plcuda_include {<any of PG-Strom's cuda_xxxx.h libraries>}``

``#plcuda_num_threads {<value>|<function>}``

  --> tells number of threads that call the user defined function

``#plcuda_shmem_size {<value>|<function>}``

  --> tells amount of shared memory in bytes (default: 0)

``#plcuda_buffer_size {<value>|<function>}``

  --> tells amount of working buffer (default: 0)

functions have to take identical argument, then pl/CUDA handler function calls them prior to main invocations.