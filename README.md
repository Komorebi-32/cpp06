*This project has been created as part of the 42 curriculum by bkaras-g.*

# C++ Module 06

## Description

Seventh module of the C++ series at 42. Three exercises, each built around the C++ cast that fits the problem.

**What it covers:** `static_cast`, `reinterpret_cast`, `dynamic_cast`, type detection, run-time type identification.

| Exercise | Program | What it does |
|---|---|---|
| `ex00` | `convert` | Detects the type of a literal and converts it to `char`, `int`, `float` and `double`, including `nan`, `inf` and overflows. |
| `ex01` | `serialize` | Turns a pointer into an integer (`uintptr_t`) and back, and checks that the address is unchanged. |
| `ex02` | `whoareyou` | Creates an `A`, `B` or `C` at random, then finds its real type from a base pointer and a base reference. |

`ex00/test_script.sh` runs `convert` on about 30 inputs: usual values, pseudo-literals, overflows and invalid strings.

## Instructions

You need a C++ compiler and `make`. Each exercise has its own folder and its own `Makefile`, and compiles with `-Wall -Wextra -Werror` in C++98.

```bash
git clone https://github.com/Komorebi-32/cpp06.git
cd cpp06/ex00
make
```

`make clean` removes the object files, `make fclean` also removes the program, and `make re` rebuilds everything.

### Examples

```console
$ ./convert 42.0f
char: '*'
int: 42
float: 42.0f
double: 42.0
$ ./convert nan
char: impossible
int: impossible
float: nanf
double: nan
```

## Resources

- [cppreference: `static_cast`](https://en.cppreference.com/w/cpp/language/static_cast)
- [cppreference: `reinterpret_cast`](https://en.cppreference.com/w/cpp/language/reinterpret_cast)
- [cppreference: `dynamic_cast`](https://en.cppreference.com/w/cpp/language/dynamic_cast)
- [Subject of the module](en.subject.cpp06.pdf) (PDF)

### How AI was used

This README was drafted with Claude (Anthropic) from the source code and the subject.

<!-- TODO (bkaras-g): the 42 subject asks how AI was used, for which tasks and which parts. Complete this section before merging. -->
