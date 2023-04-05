This journal page details various concepts (and relative syntax) I have learned throughout the MATLAB coding block.

# Syntax & Semantics

MATLAB, compared to racket, is much closer in syntax/structure to more well known languages such as Python and JavaScript.
MATLAB provides many applications for both procedural and object-oriented programming. 

## Contents
* [Variable Definition]()
* [Functions]()
* [Math]()
* [Sources]()
_______
### Variable definition
Variables in MATLAB are dynamically typed. 
This means no data type needs to be specified on initialization:

```matlab
x = 123; % will set x to the number 123
x = "123"; % will set x to a string reading '123'
```

To get the type of a variable, you can use the `class` keyword:
```matlab
x = "123";
disp(class(x));
```
This will have the output:
```
double
```
_______
### Functions
Function declaration is similar to Python or JavaScript: 

```matlab
function printValue(x)
   disp("Value: " + x);
end
```
Function calling is also familiar:
```matlab
printValue(3);
```
Output:
```
Value: 3
```
You can also define the function's output as a variable. 
This allows function calls in positions normally variables would occupy. 

This is reminiscent of Java where you define a function output's data type except in MATLAB this is more dynamic.
```matlab

% calling the function where a variable could go
disp("Adding 2 and 3 together gets: " + addTogether(2, 3));

% declaring the function
function [result] = addTogether(x, y)
   result = x + y;
end
```
Output:
```
Adding 2 and 3 together gets: 5
```
______

### Looping and Conditionals
There are two types of loops in MATLAB: `for` loops and `while` loops. These loops function exactly like the ones found in languages such as Python and JavaScript.

```matlab
for i = 1:5
   disp(i);
end % end keyword is used to indicate the function's end
```
```matlab
i = 5
while i != 0
   disp(i)
   i = i - 1;
end
```
output:
```
1
2
3
4
5
```
```
5
4
3
2
1
```
_____
### Sources

# Data Structures and Libraries
Interestingly, all data types in MATLAB seem to point back to an array. 

We can declare a variable: `x = 1` then call for `x` at its first index: `x(1)` and it will return its value `1`.

So technically all data that is entered/created is a data structure of some kind. 
This ties into MATLAB's main use case very well. It's the expression and manipulation of matrices/array based math.

Some syntax regarding arrays:
To get a specific index:
```matlab
arr = [1, 2, 3]
arr(2) % Will return '2'
```

Since all data is a matrix of some kind (arrays being a 1-D matrix), we can call for specific rows and columns:
```matlab
matrix = [1 3 5; 2 4 6; 7 8 10]
matrix(2, 3) % This will return the second row, third column, which is '6'
```
______
### Source
- https://www.mathworks.com/help/matlab/learn_matlab/matrices-and-arrays.html

# Supported Paradigms

MATLAB is multi-paradigm like the rest we've covered. It features four paradigms:

- functional
- imperative 
- procedural 
- object-oriented

### Source
- https://www.cdslab.org/matlab/notes/preliminary-foundations/matlab-for-beginners/index.html

# Under the Hood
MATLAB is a scripting based language that is interpreted and compiled within Mathwork's MATLAB software.

MATLAB provides two-way integration with a large list of programming languages. Some of which include:
- C++
- Java
- Python

A proper list and specific integration steps can be found [here](https://www.mathworks.com/help/matlab/external-language-interfaces.html)