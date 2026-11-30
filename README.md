# Libft - C Library for 42 School

## Overview

Custom C library developed as part of the 42 School curriculum. Contains utility functions commonly used in systems programming, serving as a foundation for all subsequent projects in the curriculum.

## Functions Implemented

### String Manipulation
- `ft_strlen` - Returns length of string
- `ft_strlcpy` / `ft_strlcat` - Safe copy and concatenation
- `ft_strncmp` - Compare strings (up to n characters)
- `ft_strchr` / `ft_strrchr` - Find character in string
- `ft_strnstr` - Find substring within string
- `ft_strtrim` - Remove specified characters from ends
- `ft_substr` - Create substring
- `ft_split` - Split string into array

### Character Handling
- `ft_isalnum`, `ft_isalpha`, `ft_isascii`, `ft_isdigit`, `ft_isprint`
- `ft_tolower` / `ft_toupper` - Case conversion

### Memory Management
- `ft_calloc` - Allocate and zero-initialize memory
- `ft_strdup` - Duplicate string

### Linked Lists
Complete list manipulation functions:
- `ft_lstnew`, `ft_lstadd_front`, `ft_lstsize`, `ft_lstlast`
- `ft_lstadd_back`, `ft_lstdelone`, `ft_lstclear`
- `ft_lstiter`, `ft_lstmap`

### Formatting
- `ft_printf` - Custom formatted output (s, d, x, X, u, p, c, %, *)

### File Reading
- `get_next_line` - Read line by line from file descriptors

## Build Instructions

```bash
make          # Compile the library
make clean    # Remove object files (*.o)
make fclean   # Remove all generated files (including libft.a)
make re       # Clean and rebuild
```

### Debug Mode

For debugging with Valgrind:

```bash
make debug    # Compile with debugging symbols and run tests
```

## Project Statistics

| Metric | Value |
|--------|-------|
| Functions implemented | 42+ |
| Lines of code | ~1500 |
| Development time | 7 days intensive |
| Standard compliance | C99 |

## Academic Context

This project is part of the "Libft" module at 42 School. It serves as the foundation for all subsequent projects including:
- ft_printf
- get_next_line
- pipex
- push_swap
- cub3d
- so_long

All functions strictly follow the official specifications provided by 42 School.

## Testing

The library can be tested using Valgrind to check for memory leaks:

```bash
valgrind --leak-check=full ./your_program
```

## Links

- [42 School](https://www.42network.org/)
- [My GitHub](https://github.com/Nicollito)
- [LinkedIn Profile](https://www.linkedin.com/in/nicolas-madelaine-7211b22b2/)
