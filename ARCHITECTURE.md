# Numpilio architecture

Operate on typed numeric arrays with native reductions, scans, quantiles and BLAS routines.

## Usage boundary

Choose a dtype when building an array. Building the native module from source requires a C toolchain.

## Package boundary

The repository builds `numpilio` from the directory of the same name at the repository root. Start at [the public API](numpilio/__init__.py).

This package has no runtime dependency on another Papilio project.

The Python package calls the extension built from `bindings/`. The C implementation lives in `native/`. CMake installs the extension into the wheel.
