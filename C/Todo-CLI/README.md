# Todo CLI

A menu-driven command-line to-do list written in C.

## Features

- Add a task
- View all tasks
- Mark a task as completed
- Delete a task

## Concepts practiced

Structures, arrays, functions, pointers, loops, conditional statements, and basic string handling with `fgets()` and `string.h`.

## Source code

[View `todo_cli.c`](todo_cli.c)

## Compile and run

From this directory:

```bash
gcc todo_cli.c -o todo_cli
./todo_cli
```

Tasks are stored in memory while the program runs; they are not saved to a file.
