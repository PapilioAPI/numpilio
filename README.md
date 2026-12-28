<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PapilioAPI/papilio-numeric/main/assets/banner-dark.svg">
    <img src="https://raw.githubusercontent.com/PapilioAPI/papilio-numeric/main/assets/banner-light.svg" width="540" alt="Papilio Numeric">
  </picture>
  <h1>Papilio Numeric</h1>
  <p dir="auto">One-dimensional arrays, typed buffers and native numeric operations.</p>
  <p>
    <a href="CHANGELOG.md"><img alt="Development version 0.1.0" src="https://img.shields.io/badge/development-0.1.0-705AC2"></a>
    <img alt="Python 3.11 through 3.14" src="https://img.shields.io/badge/python-3.11%E2%80%933.14-705AC2">
    <a href="LICENSE"><img alt="MIT + BSD" src="https://img.shields.io/badge/license-MIT%20%2B%20BSD-705AC2"></a>
    <a href="https://t.me/papilio_framework"><img alt="Papilio on Telegram" src="https://img.shields.io/badge/Telegram-Papilio-229ED9"></a>
  </p>

[فارسی](README.fa.md) · [Guides](docs/README.md) · [Changelog](CHANGELOG.md) · [Contributing](CONTRIBUTING.md)

</div>

## Installation

This development version is available from source. Run the command from the repository root.

Build with a C11 compiler and CPython development headers. The wheel includes OpenBLAS for compatible dot products.

```sh
python -m pip install .
```

## Quick start

```python
import papilio_numeric as numeric

values = numeric.array([-2.0, 3.0, 5.0], dtype=numeric.f32)
positive = numeric.gt(values, 0)
assert numeric.mean(values, where=positive) == 4.0
assert numeric.percentile(values, 75, where=positive) == 4.5
```

## Guides

| Module | Use |
| --- | --- |
| [Arrays](docs/numeric.md) | Construct typed arrays or borrow compatible buffers. |
| [Math](docs/numeric.md) | Combine arrays, broadcast scalars and compare elements. |
| [Statistics](docs/numeric.md) | Reduce selected values and compute quantiles and running totals. |
| [Buffers](docs/README.md) | Understand memory ownership and temporary allocations. |

## License

[MIT + BSD](LICENSE)

The wheel includes OpenBLAS notices in `papilio_numeric/_internal/licenses/OpenBLAS.txt`.
