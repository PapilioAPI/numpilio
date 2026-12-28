# Numpilio examples

## Quick start

```python
import numpilio as numeric

values = numeric.array([-2.0, 3.0, 5.0], dtype=numeric.f32)
positive = numeric.gt(values, 0)
assert numeric.mean(values, where=positive) == 4.0
assert numeric.percentile(values, 75, where=positive) == 4.5
```

## Guides

| Module | Use |
| --- | --- |
| [Arrays](numeric.md) | Construct typed arrays or borrow compatible buffers. |
| [Math](numeric.md) | Combine arrays, broadcast scalars and compare elements. |
| [Statistics](numeric.md) | Reduce selected values and compute quantiles and running totals. |
| [Buffers](README.md) | Understand memory ownership and temporary allocations. |
