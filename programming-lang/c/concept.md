# General c/cpp concept

<!--toc:start-->

- [General c/cpp concept](#general-ccpp-concept)
  - [cpp pointer declaration parenthesis](#cpp-pointer-declaration-parenthesis)
  <!--toc:end-->

## cpp pointer declaration parenthesis

```c
// 1. no (), look right, see [] -> array of
// 2. look left, see int*
// -> array 5 of, int pointer
int *arr[5]; //
// 1. see (*), pointer of
// 2. look right, see [] -> array of
// 3. look left, see int
// -> pointer to, array 5 of, int
int (*arr)[5]; //
// to understand parenthesis pointer, the
// familiar function pointer declaration is
// a good reference
// 1. see (), pointer of
// 2. look right, see (), a function with no argument
// 3. look left, see int, the function returns int
// -> pointer to, function w/o argument, that returns int
int (*func)(); //

```
