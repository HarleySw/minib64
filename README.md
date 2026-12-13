# minib64

A small and lightweight Base64 encoding and decoding library written in C. I made it to learn base64.

## Features

* Base64 encoding
* Base64 decoding
* Simple C API
* No external dependencies
* CMake build system
* Static library support

## Requirements

* C compiler (C11)
* CMake 3.16 or later

## Build & Install

Install headers to `/usr/local/include/minib64/` and static library to `/usr/local/lib/` (or `/usr/local/lib64/` depending on your system):

```bash
cmake -S . -B build
cmake --build build
sudo cmake --install build
```

## Usage

Include the header in your C source file:

```c
#include <minib64/base64.h>
```

### With GCC (without CMake)

```bash
gcc main.c -lminib64 -o main
```

*(Note: `-lminib64` must appear after `main.c` when linking a static library. If your linker does not search `/usr/local` by default, add `-I/usr/local/include -L/usr/local/lib` or `-L/usr/local/lib64`.)*

### With CMake

**Using the installed library:**

```cmake
cmake_minimum_required(VERSION 3.16)
project(app LANGUAGES C)

find_path(MINIB64_INCLUDE_DIR minib64/base64.h REQUIRED)
find_library(MINIB64_LIBRARY minib64 REQUIRED)

add_executable(app main.c)
target_include_directories(app PRIVATE ${MINIB64_INCLUDE_DIR})
target_link_libraries(app PRIVATE ${MINIB64_LIBRARY})
```

```bash
cmake -S . -B build
cmake --build build
```

**Or as a subdirectory:**

```cmake
add_subdirectory(path/to/minib64)
target_link_libraries(app PRIVATE minib64)
```

## Running Tests

Tests use the [Unity](external/unity) submodule. Initialize it first if needed:

```bash
git submodule update --init --recursive
```

Build and run tests with CTest:

```bash
cmake -S . -B build -DBUILD_TESTING=ON
cmake --build build
ctest --test-dir build --output-on-failure
```

## Reference

- [RFC 4648](https://www.rfc-editor.org/info/rfc4648/)