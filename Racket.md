-This journal page details various concepts (and relative syntax) I have learned throughout the Racket coding block.
# Syntax & Semantics
Racket is a functional language, meaning it relies very heavily on performing functions rather than creating and manipulating objects in a more
object oriented language such as Python or Javascript.
\
Also, absolutely everything needs to be in brackets `()` from defining functions, calling functions, printing to stdout, if statements, variable definiton, etc...
\
Most files end up with large trails of brackets `))))))`, so be careful and considerate with formatting if you plan to edit files at a later date.
## Contents
* [Variable Definition](https://github.com/CS2613-WI2023/journal-Jaeg6/wiki/Racket#variable-definition)
* [Functions](https://github.com/CS2613-WI2023/journal-Jaeg6/wiki/Racket#classes)
* [Sources](https://github.com/CS2613-WI2023/journal-Jaeg6/wiki/Racket#sources)
_______
### Variable definition

Variables, like Python and Javascript, seem to be dynamically typed. That is, their data type is determined only when data is given to the variable
I have learned to define variables in racket in two ways:

The simpler method is as follows:
```rkt
(define var-name value)
```
where `var-name` is the name of the variable and `value` is its value

The other method of variable definition involves using the `let` keyword.
```rkt
(let ([x val] [y val]) body... )
```
The `let` keyword locally binds the created variables `x` and `y` such that they can only be accessed within the scope of the `let` procedure that they are in.
This is in contrast to using `define` which allows for variable access within a larger scope (for ex. the whole function).

In both cases, variables can be overwritten with new data with the `set!` keyword:
```rkt
(set! var-name new-value)
```
Variables can be set to any new value and will assume the data type of the new value.
_______
### Functions

The meat of Racket programming will be taking place within functions. Unlike with Python or Javascript, There are no classes. 

Function definition is as follows:
```rkt
(define (func-name param1 param2) body... )
```
where `func-name` represents the function's name when you wish to call it. `param1` and `param2` are parameters.

`body...` represents where the actual procedures will take place when the function is called.

Example function creation and call:
```rkt
(define (add-values x y)
  (+ x y) ;x + y
)

(add-values 1 2)
```
Output:
```
3
```

# Data Structures and Libraries

# Supported Paradigms
