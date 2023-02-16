This journal page details various concepts (and relative syntax) I have learned throughout the Javascript coding block.
# Syntax & Semantics
## Contents
* [Variable Definition](https://github.com/CS2613-WI2023/journal-Jaeg6/wiki/JavaScript#variable-definition)
* [Classes](https://github.com/CS2613-WI2023/journal-Jaeg6/wiki/JavaScript#classes)
* [Sources](https://github.com/CS2613-WI2023/journal-Jaeg6/wiki/JavaScript#sources)

### Variable definition

Like Python, javascript variables are dynamically typed. This meaning, initial definition of a variable does not define its type. Instead its type is defined when the variable points to data. The type of data determines the variable's type. 

I have learned of two ways to define variables:

A constant variable is defined as follows:
```js
const foo;
```

A regular variable is defined as follows:
```js
var bar;
```
Note that a data type is not defined.
\
\
\
Let's give the variable `bar` some data:
```js
bar = 12;
```

Using the `typeof` operator will now show the variable's type
```js
console.log(typeof bar) //this will return "number"
```
Changing the data to a different type will result in the variable's type changing:
```js
bar = "hello"
console.log(typeof bar); //this will return "string"
```

### Classes

A Class serves as a definition for a custom object

Example creating a class in javascript:

```js
class Human {
  constructor(name, age)
  {
    this.name = name;
    this.age = age;
  }
}
```

Creating a new object:
```js
const dave = new Human("Dave", 46);
```

Easily "get" or "set" class instance variables like so:
```js
console.log(dave.name); //will return dave's name: "Dave"
console.log(dave.age); //will return dave's age: 46

dave.age = 47 // changing Dave's age
console.log(dave.age); //will return dave's new age: 47
```

Classes can have private instance variables too:
```js
class Human {
  #name; //initialize private variable called "name" using the prefix '#'
  #age;
  constructor(name, age)
  {
    // when getting or setting private variables, the variable is prefixed with '#'
    this.#name = name;
    this.#age = age;
  }
}
```
### Sources:

#### Variable definition:
https://www.javatpoint.com/javascript-variable#:~:text=A%20JavaScript%20variable%20is%20simply,or%20dollar(%20%24%20)%20sign.

#### Classes:
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes


# Data Structures and Libraries
Javascipt has a couple of data structures that I have discovered or used throughout the assignments. Below are a few I found and some short excerpts about each
### Arrays - Stacks - Queues
Like in many other programming languages, arrays are simple solutions to organizing and storing data. 
```js
const colours = []; //initialization
colours = ["red", "green", "blue"];
```
Arrays also have built in functions to simulate stacks and queues:
```js
//stacks
const colours = []; //initialization
colours.push("red", "green"); //pushing red and green to the front of the array
colours.pop(); //will pop "green" off the back of the array. Will return the popped item

//queues
colours.push("blue"); //current queue: ["blue", "red"]
colours.shift(); //queue: ["red"], "blue" is returned
```
### Linked lists
Linked lists involve a bit more setup but are able to store a much more detailed set of values, all of which do not need to share the same type. The implementation is very similar to Java's implementation.
In a linked list implementation, a new class is created to serve as a node in the list which will contain the appropriate values to be stored as well as a 'link' to the next item in the list:
```js
class linkedList
{
   constructor(head = null)
   {
       this.data = data; //desired data to store in the list
       this.head = head; //initialize the linked list's link 
   }
}
```
further functions will have to be written in order to manipulate or retrieve the data within a specific node in a list.

There are many more data structures that I have not had the opportunity to work with. You can find more information about additional data structures in the [Sources](https://github.com/CS2613-WI2023/journal-Jaeg6/wiki/JavaScript#basic-data-structures) section

### Sources:
#### Basic data structures:
https://www.simplilearn.com/common-data-structures-in-javascript-article

# Supported Paradigms
Javascript supports multiple paradigms. This section will go over the various existing paradigms.

### Object-Oriented
Javascript has many functions for creating, manipulating, and accessing `objects`. Classes are used to define a new, custom, `object` which can be filled with ways to manipulate that object's stored data.
Example class creation:
```js
class newObject()
{
  //class specific variables for storing class specific data
  #name;
  #age;

  //when a newObject() is created, initialized required data with the constructor
  constructor(name, age)
  {
    this.#name = name;
    this.#age = age;
  }

  //further functions can be created to get or set object data or even apply this object's data in a different way
}
```
# Under the Hood
This section will cover details about how javascript is functioning in the backgroud, as well as where it is most applicable.

### Interpretation
Javascript is a programming language primarily used by web browsers. Much of its functionality is built under the pretense that it will be interpreted by a browser. Javascript's role in a browser, as opposed to HTML, is to provide a more interactive and dynamic experience to the user. An experience HTML can not provide due to a lack of features.

### Memory management
Javascripts approach to memory management is an automated system. When new data is created, memory will automatically be allocated to that data and similarly, if said data is removed, that memory will automatically be freed up for additional use. The term `garbage collection` is often used to describe the process of freeing unused memory.

The limitations of an automated system is often that the user lacks any sort of control of how memory is allocated and freed.
There are a few flags a user can define when running their javascript file:

the `max-old-space-size` flag allows the user to adjust the available heap memory to the program
```
node --max-old-space-size=2000 main.js
```

the `expose-gc` and `inspect` flags will print out additional information to `stdin` about the garabage collection process, helping users to debug memory issues within their progam:
```
node --expose-gc --inspect main.js
```


### Sources:
#### Javascript Wikipedia page:
https://en.wikipedia.org/wiki/JavaScript

#### Memory Management:
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Memory_Management