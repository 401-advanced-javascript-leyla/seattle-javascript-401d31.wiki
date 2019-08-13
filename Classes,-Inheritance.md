* Functional programming produces abstraction through clever ways of combining functions.
    Essentially, FP asks us to wrap virtually everything in functions, 
  write lots of small reusable functions and simply call them one after 
  the other to get the result like: (func1.func2.func3) or in a compose 
  fashion, like: func1(func2(func3())).
* Functions that operate on other functions are called higher-order functions.
* Using more abstract (higher level) constructs results in more information and less noise. It helps us to get cleaner code.

## Inheritance 
* In JS, you can create and inherit from objects without classes and class inheritance.
  Its combination of delegate prototypes, runtime object extension, and closures allow you to express three distinct kinds of prototypes in JavaScript, which provide significant advantages over class inheritance.

* In JS any function can create new objects. When it’s not a constructor function, it’s called a factory function.

* Functions created for the purpose of extending existing objects are commonly referred to as functional mixins. The primary advantage of using functions for extension is that it allows you to use the function closure to encapsulate private data. In other words, you can enforce private state.

* Concatenative inheritance: The process of inheriting features directly from one object to another by copying the source objects properties. In JavaScript, source prototypes are commonly referred to as mixins.

