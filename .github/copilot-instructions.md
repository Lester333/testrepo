# Copilot instructions

## Project overview

This is a minimal standalone C program. `main.c` is the entry point; it writes `Hey!` to standard output. `readme.md` currently contains only `Hi!`.

## Build and run

There is no build system or test suite. Compile from this directory with:

```sh
cc -std=c11 -Wall -Wextra -Wpedantic main.c -o main
./main
```

The program's output should be `Hey!`. Recompile and run it as the smoke check after changing the C source.

## Code conventions

- Keep the program in standard C and include only the headers it uses.
- Use four spaces for indentation, braces on their own lines, and return `0` from successful `main`.
- Use `puts` for simple newline-terminated output.
