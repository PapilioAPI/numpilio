# Papilio Numeric documentation

[Arrays and operations](numeric.md) covers construction, masks, numeric
types, reductions, quantiles and floating-point dot products.

## Buffer ownership

`from_buffer` borrows compatible memory. Keep the underlying data unchanged
during computation. Elementwise results own their output buffers. Quantiles
need scratch space to select values without reordering the source.

## Benchmark

Install NumPy for the comparison and run `python benchmarks/numeric.py`.
It checks the results and times repeated operations on ready buffers.
