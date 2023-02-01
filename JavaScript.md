# Javascript Journal entries

This journal page details various concepts (and relative syntax) I have learned throughout the Javascript coding block.
## Contents
- [Classes](https://github.com/CS2613-WI2023/journal-Jaeg6/wiki/JavaScript#classes)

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
