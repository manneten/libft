# libft

A C library implementing standard C functions and additional utilities for 42 School.

## Description

This project is part of the 42 School curriculum. The goal is to re-implement various standard C library functions and additional utility functions that will be useful throughout the curriculum.

## Compilation

To compile the library:
```bash
make
```

To compile with bonus functions (linked list functions):
```bash
make bonus
```

To clean object files:
```bash
make clean
```

To clean everything (object files and library):
```bash
make fclean
```

To recompile:
```bash
make re
```

## Functions

### Part 1 - Libc functions

Character checks:
- `ft_isalpha` - check for alphabetic character
- `ft_isdigit` - check for digit
- `ft_isalnum` - check for alphanumeric character
- `ft_isascii` - check for ASCII character
- `ft_isprint` - check for printable character

Character conversions:
- `ft_toupper` - convert to uppercase
- `ft_tolower` - convert to lowercase

String operations:
- `ft_strlen` - calculate string length
- `ft_strchr` - locate character in string
- `ft_strrchr` - locate character in string (from end)
- `ft_strncmp` - compare strings
- `ft_strnstr` - locate substring
- `ft_strlcpy` - size-bounded string copying
- `ft_strlcat` - size-bounded string concatenation
- `ft_strdup` - duplicate string

Memory operations:
- `ft_memset` - fill memory with constant byte
- `ft_bzero` - zero a byte string
- `ft_memcpy` - copy memory area
- `ft_memmove` - copy memory area (handles overlap)
- `ft_memchr` - scan memory for character
- `ft_memcmp` - compare memory areas

Conversion:
- `ft_atoi` - convert ASCII string to integer

Memory allocation:
- `ft_calloc` - allocate and zero memory

### Part 2 - Additional functions

String manipulation:
- `ft_substr` - extract substring
- `ft_strjoin` - concatenate two strings
- `ft_strtrim` - trim characters from string
- `ft_split` - split string by delimiter

Conversion:
- `ft_itoa` - convert integer to ASCII string

String application:
- `ft_strmapi` - apply function to each character
- `ft_striteri` - apply function to each character with index

Output functions:
- `ft_putchar_fd` - output character to file descriptor
- `ft_putstr_fd` - output string to file descriptor
- `ft_putendl_fd` - output string with newline to file descriptor
- `ft_putnbr_fd` - output integer to file descriptor

### Bonus - Linked list functions

- `ft_lstnew` - create new list element
- `ft_lstadd_front` - add element at beginning of list
- `ft_lstadd_back` - add element at end of list
- `ft_lstsize` - count elements in list
- `ft_lstlast` - get last element of list
- `ft_lstdelone` - delete one element
- `ft_lstclear` - delete all elements
- `ft_lstiter` - iterate over list
- `ft_lstmap` - iterate and apply function to create new list

## Usage

Include the header in your C file:
```c
#include "libft.h"
```

Compile your program with the library:
```bash
cc your_program.c -L. -lft -I.
```
