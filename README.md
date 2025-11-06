# 🧠 Libft  
### Your very first C library

---

## 📘 Overview
**Libft** is the first project at **42 School**.  
The goal is to recreate standard C library functions and add new useful utilities,  
forming your own reusable library — `libft.a`.  

This library will serve as a foundation for all your future 42 projects.

---

## 🧩 Parts

### **Part 1 — Libc Functions**
Reimplement basic C standard functions like:
> `ft_strlen`, `ft_memcpy`, `ft_strncmp`, `ft_atoi`, `ft_strdup`, etc.

### **Part 2 — Additional Functions**
Functions to manipulate strings and memory dynamically:
> `ft_substr`, `ft_strjoin`, `ft_split`, `ft_itoa`, `ft_strmapi`, etc.

### **Bonus — Linked Lists**
A set of list-handling utilities using:
```c
typedef struct s_list {
    void            *content;
    struct s_list   *next;
} t_list;


