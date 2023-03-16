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
* [Functions](https://github.com/CS2613-WI2023/journal-Jaeg6/wiki/Racket#functions)
* [Math](https://github.com/CS2613-WI2023/journal-Jaeg6/wiki/Racket#math)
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

The meat of Racket programming will be taking place within functions.

Function definition is as follows:
```rkt
(define (func-name param1 param2) body... )
```
where `func-name` represents the function's name when you wish to call it. `param1` and `param2` are parameters.

`body...` represents where the actual procedures will take place when the function is called.

Example function creation and call:
```rkt
(define (add-values x y) ;function creation
  (+ x y) ;x + y
)

(add-values 1 2) ;function call
```
Output:
```
3
```
______

### Math
Performing arithmetic in Racket is a little more convoluted than Python or JS. The syntax is slightly different:
```rkt
(+ 5 8) ;This performs the operation: 5 + 8
```
The operator comes first, then the first value, followed by the second value.
Other examples:
```rkt
(- 5 8) ;5 - 8
(* 5 8) ;5 * 8
(/ 5 8) ;5 / 8
```
_____
### Sources
https://docs.racket-lang.org/reference/define.html

https://docs.racket-lang.org/reference/let.html

https://docs.racket-lang.org/heresy/math.html

# Data Structures and Libraries

In Racket, there are a few data structures to be aware of:

- pair
- list
- hash table
- association list
- vector
- structure type

I explored two of these types being: `pair` and `list`

### Pair
A `pair` is a structure that holds only two values (hence the name pair). Pairs are often created using the `cons` keyword, which combines two values into a `pair` together:
```rkt
(cons x y) ;creates a pair: (x, y)
```
This returns a new pair:
```
'(4 . 5)
```
______
### List
A `list` is a data structure, similar to pair, that holds (potentially) an infinite amount of data. Lists can be initialized as a value for a varialbe:
```rkt
(define lst '(1 2 3))
```
Note the `'` character before the brackets. This tells Racket that these brackets enclose a `list` of values.

Lists can function as `pairs` as well, and can therefore be a parameter for the `cons` function:
```rkt
(define lst '(1 2 3))
(cons 4 lst)
```
The return value is a new list:
```
`(4 1 2 3)
```

______
### Source
https://beautifulracket.com/explainer/data-structures.html

# Supported Paradigms
