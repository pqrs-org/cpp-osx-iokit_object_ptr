[![Build Status](https://github.com/pqrs-org/cpp-osx-iokit_object_ptr/workflows/CI/badge.svg)](https://github.com/pqrs-org/cpp-osx-iokit_object_ptr/actions)
[![License](https://img.shields.io/badge/license-Boost%20Software%20License-blue.svg)](https://github.com/pqrs-org/cpp-osx-iokit_object_ptr/blob/main/LICENSE.md)

# cpp-osx-iokit_object_ptr

A smart pointer of `io_object_t`.

## Requirements

cpp-osx-iokit_object_ptr depends the following classes.

- [pqrs::osx::kern_return](https://github.com/pqrs-org/cpp-osx-kern_return)

## Install

Copy `include/pqrs` and `vendor/vendor/include` directories into your include directory.

## Refreshing vendored dependencies

Run the following command from the repository root.

```shell
make -C vendor update
```
