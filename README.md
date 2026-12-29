<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" width="540" alt="Numpilio">
  </picture>
  <h1>Numpilio</h1>
  <p dir="ltr">
    <a href="https://github.com/PapilioAPI/numpilio/blob/main/CHANGELOG.md"><img alt="Repository version 0.1.0" src="https://img.shields.io/badge/version-0.1.0-2458B8"></a>
    <a href="https://pypi.org/project/numpilio/"><img alt="PyPI" src="https://img.shields.io/pypi/v/numpilio?color=2458B8"></a>
    <a href="https://t.me/papilio_framework"><img alt="Papilio Telegram channel" src="https://img.shields.io/badge/Telegram-Papilio-26A5E4?logo=telegram&amp;logoColor=white"></a>
    <a href="https://pypi.org/project/numpilio/"><img alt="Python 3.11+" src="https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&amp;logoColor=white"></a>
    <a href="https://github.com/PapilioAPI/numpilio/blob/main/LICENSE"><img alt="MIT and BSD licenses" src="https://img.shields.io/badge/license-MIT%20%2B%20BSD-7C3AED"></a>
  </p>
  <p>
    <a href="https://github.com/PapilioAPI/numpilio/tree/main/docs">Documentation</a> ·
    <a href="https://github.com/PapilioAPI/numpilio/releases">Releases</a> ·
    <a href="https://github.com/PapilioAPI/numpilio/blob/main/CHANGELOG.md">Changelog</a> ·
    <a href="https://github.com/PapilioAPI/numpilio/blob/main/CONTRIBUTING.md">Contributing</a> ·
    <a href="https://github.com/PapilioAPI/numpilio/issues">Issues</a> ·
    <a href="https://github.com/PapilioAPI/numpilio/blob/main/README.fa.md">فارسی</a>
  </p>
</div>

Operate on typed numeric arrays with native reductions, scans, quantiles and BLAS routines.

Choose a dtype when building an array. Building the native module from source requires a C toolchain.

## Installation

```sh
python -m pip install numpilio
```

## Quickstart

Multiply prices by quantities, sum only lines above 250 and calculate a dot product. The output is 800 and 32.0.

```python
import numpilio as numeric

prices = numeric.array([150, 200, 125], dtype=numeric.i32)
quantities = numeric.array([2, 1, 4], dtype=numeric.i32)
totals = numeric.mul(prices, quantities)
selected = numeric.gt(totals, 250)
print(numeric.sum(totals, where=selected))

x = numeric.array([1.0, 2.0, 3.0], dtype=numeric.f64)
y = numeric.array([4.0, 5.0, 6.0], dtype=numeric.f64)
print(numeric.dot(x, y))
```

## Related packages

[`wingpilio`](https://github.com/PapilioAPI/wingpilio) · [All Papilio packages](https://github.com/PapilioAPI/papilio#explore-the-ecosystem)

## License

NumPilio’s source code is [MIT licensed](https://github.com/PapilioAPI/numpilio/blob/main/LICENSE). Built wheels include OpenBLAS with its own BSD notices in `numpilio/_internal/licenses/OpenBLAS.txt`. The wheel metadata lists both licenses.

---

[Architecture](https://github.com/PapilioAPI/numpilio/blob/main/ARCHITECTURE.md) · [Contributing](https://github.com/PapilioAPI/numpilio/blob/main/CONTRIBUTING.md) · [Security](https://github.com/PapilioAPI/numpilio/blob/main/SECURITY.md)
