# C Info

## C Features

- Memory Management
- Pointers


## C Datatypes

- Basic
- Derived
- Enumerated
- Void

## Dangling/Stale Reference Pointers

- Occurs when a pointer references a memory location that has been deleted.

## Scope

- The area in which a function or variable can be directly accessed.
- All identifiers are lexically/statically scoped.

## Static Variables and Functions

- Static Variables and functions will have their scope restricted to the function/file in which they are declared.

## Assigning Dynamic Memory

- `malloc()` loads memory but doesn't change the values inside the block.
- `calloc()` loads memory and sets the block to all 0s.

## Storing Negative Integers

- Take ones complement of number then add 1.
- 10101 (21) -> 01010 -> 01011 (-21)

## Actual Parameters vs Formal Parameters

- Parameters sent from the main function to the subdivided function are called as actual parameters and the parameters which are declared in the subdivided function are formal parameters

## `main()`

- Not using a `main()` function will allow the program to compile but won't be able to execute.

## Nested Structures

- Data members of one structure referred by the data member of another function is a nusted structure.

## C Tokens

- Keywords, Constants, Special Symbols, Strings, Operators, and Identifiers.

## Preprocessor

- Directives to the compiler that can use functions and macros used before compilation, the results of which are put in place when compiling.


