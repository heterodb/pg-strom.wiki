## Known Issues

This page introduces known issues.

### Calculation errors in floating-point number
PG-Strom handles calculations in asynchronous manner. It means nobody can guarantee order of calculations, and it may lead different results in calculation of floating-point number from the ones by vanilla PostgreSQL due to the nature of floating-point numbers.
It is unavoidable under the PG-Strom. If you need strictly same results with CPU's one, consider to represent your value with integer or turn off PG-Strom.
