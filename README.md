# ft_printf

**A rewrite of the C printf function, with my own conversion handlers.**

**English** · [Català](README.ca.md) · [Español](README.es.md)

`Part of the 42 Barcelona Common Core` · `Rank 1` · `C` · `Variadic functions`

---

## Description

`ft_printf` reproduces the behaviour of `printf`: it reads a format string, finds each `%` conversion and prints the matching argument. It returns the number of characters written, like the original.

## What it teaches

- **Variadic functions** with `va_list`, `va_start`, `va_arg` and `va_end`.
- Converting numbers to text in base 10 and base 16.
- Printing memory addresses (`%p`).
- Organising a project into modules with a clean header and a static library.

## How it works

The main loop walks the format string character by character. Normal characters are printed directly. When it finds `%`, it reads the next character and calls the handler for that type, which returns how many characters it printed.

| Conversion | Prints |
|:--:|:--|
| `%c` | a character |
| `%s` | a string |
| `%p` | a pointer address in hexadecimal |
| `%d` `%i` | a signed integer |
| `%u` | an unsigned integer |
| `%x` `%X` | hexadecimal, lowercase or uppercase |
| `%%` | a percent sign |

## Build and run

```bash
git clone https://github.com/acarranz-dev/ft_printf.git
cd ft_printf
make            # builds libftprintf.a

cc main.c -L. -lftprintf -o program
```

## Project structure

```
ft_printf/
├── includes/ft_printf.h
├── src/
│   ├── ft_printf.c          # reads the format string and dispatches each conversion
│   ├── conversions/         # one file per type: char, str, int, uint, hex, pointer, percent
│   └── utils/               # itoa, uitoa, putchar, putstr, strlen, strdup
└── Makefile
```

---

[More projects on my profile](https://github.com/acarranz-dev)
