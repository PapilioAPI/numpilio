<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" width="1120" alt="Numpilio">
  </picture>
  <h1>Numpilio</h1>
</div>

[فارسی](README.fa.md) · [Guides](docs/README.md) · [Architecture](ARCHITECTURE.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [MIT](LICENSE)

Operate on typed numeric arrays with native reductions, scans, quantiles and BLAS routines.

Choose a dtype when building an array. Building the native module from source requires a C toolchain.

## Install from a checkout

Python >=3.11 · Run from the repository root in a virtual environment.

```sh
python -m pip install .
```

## Example

```python
import numpilio as numeric

values = numeric.array([2, 4, 6], dtype=numeric.i32)
assert numeric.sum(values) == 12
```

[Usage and configuration](docs/README.md) · [GitHub Issues](https://github.com/PapilioAPI/numpilio/issues)

## License

## Related packages

[`wings`](https://github.com/PapilioAPI/wingpilio) · [All Papilio packages](https://github.com/PapilioAPI/papilio#explore-the-ecosystem)

NumPilio’s source code is [MIT licensed](LICENSE). Built wheels include OpenBLAS with its own BSD notices in `numpilio/_internal/licenses/OpenBLAS.txt`. The wheel metadata lists both licenses.
