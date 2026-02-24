# AGENTS.md

## Cursor Cloud specific instructions

This is a pure C binary trees project (Holberton/ALX style). There is no build system (no Makefile, no CMake). Each task file is compiled independently with `gcc`.

### Compiling

Standard compilation command (per the Holberton style guide):

```bash
gcc -Wall -Werror -Wextra -pedantic <main-file>.c <task-file(s)>.c binary_tree_print.c -o <output> -lm
```

- Always link with `-lm` (math library) since `math.h` is included.
- Each numbered task file (e.g. `16-binary_tree_is_perfect.c`) may re-define helper functions (like `binary_tree_size`, `binary_tree_height`) inline. This means you **cannot** link multiple task files together if they contain duplicate helper definitions. Compile each task independently with its own `*-main.c` driver.

### Key files

- `binary_trees.h` — single shared header with all struct/function declarations.
- `binary_tree_print.c` — pretty-printer for tree visualization; link this into every test.
- `0-binary_tree_node.c` — node creation; dependency for most other tasks.
- `3-binary_tree_delete.c` — tree cleanup; needed for proper memory management in tests.

### Testing

There are 3 provided test mains: `0-main.c`, `1-main.c`, `2-main.c`. Additional test mains can be written following the same pattern. Example:

```bash
gcc -Wall -Werror -Wextra -pedantic 0-main.c 0-binary_tree_node.c binary_tree_print.c -o 0-node
./0-node
```

### No lint / no automated test framework

There is no linter or test framework configured. Code quality is enforced by the `gcc` flags (`-Wall -Werror -Wextra -pedantic`). Compilation without warnings is the primary correctness check.
