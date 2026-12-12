# Libft

Libft is a static C library for working with strings, memory, ASCII characters, numbers, file descriptors and singly linked lists.

This 42 project reimplements common libc routines and uses them to build higher-level helpers. For example, `ft_split` counts words, skips repeated delimiters and calls `ft_substr` for each word. It returns a NULL-terminated array. Free each word, then free the array.

## Build and use

Tested on macOS with `make`, `cc` and `ar`. From the repository root, build `libft.a` with the 36 default functions.

```sh
make
```

Save this as `example.c` next to [libft.h](libft.h). The caller owns the string returned by `ft_strtrim`.

```c
#include "libft.h"

int main(void)
{
    char *name = ft_strtrim("  Libft  ", " ");
    if (!name)
        return 1;
    ft_putendl_fd(name, STDOUT_FILENO);
    free(name);
    return 0;
}
```

Link the archive after the source file and run the program.

```console
$ cc example.c libft.a -o example
$ ./example
Libft
```

### Makefile targets

| Command | Effect |
| --- | --- |
| `make`, `make all`, `make libft.a` | Build the default functions into `libft.a`. |
| `make bonus` | Build the default library and add nine linked list functions to the same archive. |
| `make clean` | Remove default and bonus object files. Keep the archive. |
| `make fclean` | Remove the object files and archive. |
| `make re` | Run `fclean` and rebuild the default library. Run `make bonus` again if you use lists. |

## Function reference

[libft.h](libft.h) declares all 45 functions, including the bonus functions.

| Group | Functions |
| --- | --- |
| libc · ASCII tests and case conversion | `ft_isalpha`, `ft_isdigit`, `ft_isalnum`, `ft_isascii`, `ft_isprint`, `ft_toupper`, `ft_tolower` |
| libc · Memory and allocation | `ft_memset`, `ft_bzero`, `ft_memcpy`, `ft_memmove`, `ft_memchr`, `ft_memcmp`, `ft_calloc` |
| libc · Strings and integer parsing | `ft_strlen`, `ft_strlcpy`, `ft_strlcat`, `ft_strchr`, `ft_strrchr`, `ft_strncmp`, `ft_strnstr`, `ft_strdup`, `ft_atoi` |
| Extra string functions | `ft_substr`, `ft_strjoin`, `ft_strtrim`, `ft_split`, `ft_itoa`, `ft_strmapi`, `ft_striteri` |
| File descriptor output | `ft_putchar_fd`, `ft_putstr_fd`, `ft_putendl_fd`, `ft_putnbr_fd` |
| Additions to the default build | `ft_strcmp`, `ft_atof` |
| Singly linked lists (bonus) | `ft_lstnew`, `ft_lstadd_front`, `ft_lstadd_back`, `ft_lstsize`, `ft_lstlast`, `ft_lstdelone`, `ft_lstclear`, `ft_lstiter`, `ft_lstmap` |

## Limitations

- `ft_atof` returns a `float` and accepts an optional sign and decimal point. Leading whitespace yields zero, and parsing stops at an exponent marker.
- `ft_strncmp` can read one byte past the comparison limit. `ft_strlcat` scans the destination for a terminator before checking its size. Use NUL-terminated strings with both functions.
