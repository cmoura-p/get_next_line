# get_next_line

*42 Porto — Common Core | Rank 01*

## Description

get_next_line is a C programming project that implements a function capable of reading text from a file descriptor, one line at a time.

The main challenge is to preserve unread data between consecutive function calls while managing memory allocation and handling different buffer sizes.

## Learning Objectives

- File descriptors and file manipulation.
- UNIX system calls.
- Static variables and persistent function state.
- Buffer management.
- Dynamic memory allocation and deallocation.
- String manipulation.
- Multiple file descriptor management.

## Technologies

- C
- Linux / UNIX
- Git

## Function Prototype

```c
char *get_next_line(int fd);
```

The function returns the next line read from the given file descriptor, including the terminating newline when present.

It returns `NULL` when there is no more data to read or when a read error occurs.

The caller is responsible for freeing the memory allocated for each returned line.

## Project Structure

| File | Responsibility |
|---|---|
| `get_next_line.c` | Main function and line extraction |
| `get_next_line.h` | Function prototypes and buffer configuration |
| `get_next_line_utils.c` | String and memory manipulation utilities |
| `get_next_line_bonus.c` | Multiple file descriptor implementation |
| `get_next_line_bonus.h` | Bonus prototypes and configuration |
| `get_next_line_utils_bonus.c` | Bonus utility functions |

## Implementation

The implementation uses the `read()` system call to retrieve data in chunks defined by `BUFFER_SIZE`.

A static buffer preserves unread characters between function calls.

The reading process consists of:

1. Reading data from the file descriptor.
2. Extracting available characters up to the next newline.
3. Joining extracted segments to build the complete line.
4. Preserving remaining characters for the next function call.
5. Returning the dynamically allocated line.

### Bonus — Multiple File Descriptors

The bonus implementation uses a two-dimensional static buffer to maintain independent reading states for multiple file descriptors.

This allows alternating between different open files without losing their respective buffered data.

## Compilation

Clone the repository:

```bash
git clone https://github.com/cmoura-p/get_next_line.git
cd get_next_line
```

Compile the mandatory version:

```bash
cc -Wall -Wextra -Werror -c get_next_line.c get_next_line_utils.c
```

Compile the bonus version:

```bash
cc -Wall -Wextra -Werror -c get_next_line_bonus.c get_next_line_utils_bonus.c
```

### Buffer Configuration

The buffer size can be defined at compilation time using the `-D` compiler option:

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 \
    -c get_next_line.c get_next_line_utils.c
```

Default configuration:

| Version | BUFFER_SIZE |
|---|---|
| Mandatory | 300 bytes |
| Bonus | 42 bytes |

The bonus version also uses `FD_MAX`, which defaults to `FOPEN_MAX`, to define the supported file descriptor range.

## Usage

Create a `main.c` file:

```c
#include "get_next_line.h"

int main(void)
{
    int     fd;
    char    *line;

    fd = open("example.txt", O_RDONLY);
    if (fd < 0)
        return (1);
    while ((line = get_next_line(fd)) != NULL)
    {
        printf("%s", line);
        free(line);
    }
    close(fd);
    return (0);
}
```

Compile and run:

```bash
cc -Wall -Wextra -Werror main.c \
    get_next_line.c get_next_line_utils.c -o gnl

./gnl
```

For the bonus version, include `get_next_line_bonus.h` and compile with the corresponding bonus source files instead.

## Author

[cmoura-p](https://github.com/cmoura-p) — 42 Porto

Developed as part of the 42 Common Core curriculum.
