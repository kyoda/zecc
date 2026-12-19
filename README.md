# zecc

**Zephyr C Compiler**

A small self-hosting C compiler created while studying the book *[低レイヤを知りたい人のためのCコンパイラ作成入門](https://www.sigbus.info/compilerbook)* by @rui314.

The implementation is inspired by and references parts of [chibicc](https://github.com/rui314/chibicc), a minimal C compiler written in C, but it has evolved independently with its own design and implementation.

## Overview

**zecc** is a small C compiler under active development
with the goal of becoming self-hosting.

It implements a subset of the C language, including
lexical analysis, parsing, semantic analysis,
and x86-64 code generation.

It targets the System V AMD64 ABI and generates
Intel-syntax x86-64 assembly.

## Features

- Handwritten recursive descent parser
- Type system
  - Signed and unsigned integer types
  - Floating-point types (`float`, `double`, partially supported)
  - Pointer and array types
  - Structs, unions, and enums (partially supported)
  - Type definitions (`typedef`)
  - Type casts and usual arithmetic conversions
  - `sizeof` and `_Alignof`
- Expressions
  - Integer arithmetic, comparison, logical, and bitwise operations
  - Floating-point addition, negation, and comparisons
  - Pointer arithmetic
  - Constant expressions
  - Compound literals
- Variables
  - Local and global variables
  - Static global variables
  - Variable initialization
  - External declarations
- Control flow
  - `if`, `else`, `switch`, `case`, `default`
  - `for`, `while`, `do ... while`
  - `goto`, `break`, `continue`, `return`
- Functions
  - Function declarations, definitions, and calls
  - Variadic functions (partially supported)
  - Optional parameter names in function declarations
- Code generation
  - x86-64 assembly with Intel syntax
  - System V AMD64 ABI
  - SSE/SSE2 instructions for floating-point operations
- Testing
  - Comparative testing with GCC
  - Compile-error tests
- Designed for educational clarity

## Project Structure

```text
.
├── main.c             # Entry point and compiler driver
├── parse.c            # Parser and AST construction (BNF-based)
├── codegen.c          # x86-64 code generation
├── tokenize.c         # Tokenizer / lexer
├── type.c             # Type system and semantic analysis
├── test/              # Test cases for the compiler
├── Makefile           # Build system

```

## Usage Example

Compile a C file to assembly:

```sh
./zecc test/hello.c > hello.s
```

Assemble and run using GCC:

```sh
gcc -o hello hello.s
./hello
```

Or run the test suite:

```sh
make test
```

## Build

```sh
make
```

## Test

```sh
make test
```

Test using zecc :

```sh
make zecctest
```

Test using gcc :

```sh
make cctest
```

## License
This project is released under the MIT License.
It includes references to chibicc, which is also licensed under MIT.