# libft

![42](https://img.shields.io/badge/42-Urduliz-000000)
![C](https://img.shields.io/badge/C-99-A8B9CC)

My own C library, written from scratch as the first project of the 42 common core.
It re-implements part of the C standard library and adds string, memory and
linked-list utilities that I reused in later projects (`ft_printf`, `push_swap`, `so_long`…).

## What's inside

| Group | Functions |
| --- | --- |
| Characters | `ft_isalpha` `ft_isdigit` `ft_isalnum` `ft_isascii` `ft_isprint` `ft_toupper` `ft_tolower` |
| Strings | `ft_strlen` `ft_strchr` `ft_strrchr` `ft_strncmp` `ft_strnstr` `ft_strlcpy` `ft_strlcat` `ft_strdup` |
| Memory | `ft_memset` `ft_bzero` `ft_memcpy` `ft_memmove` `ft_memchr` `ft_memcmp` `ft_calloc` |
| Conversions | `ft_atoi` `ft_itoa` |
| New strings | `ft_substr` `ft_strjoin` `ft_strtrim` `ft_split` `ft_strmapi` `ft_striteri` |
| Output | `ft_putchar_fd` `ft_putstr_fd` `ft_putendl_fd` `ft_putnbr_fd` |
| Linked lists | `ft_lstnew` `ft_lstadd_front` `ft_lstadd_back` `ft_lstsize` `ft_lstlast` `ft_lstdelone` `ft_lstclear` `ft_lstiter` `ft_lstmap` |

## Usage

```bash
make          # builds libft.a
make bonus    # adds the linked-list functions
```

```c
#include "libft.h"

int main(void)
{
    char **words = ft_split("  hello  42   Urduliz ", ' ');
    // ["hello", "42", "Urduliz", NULL]
}
```

```bash
cc main.c -L. -lft -o main
```

Compiled with `-Wall -Wextra -Werror` and written following the 42 Norm.
