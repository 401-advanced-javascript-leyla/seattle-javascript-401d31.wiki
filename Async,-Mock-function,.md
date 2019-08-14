* What is Async function:
    The async function declaration defines an asynchronous function, 
  which returns an AsyncFunction object. An asynchronous function is a 
  function which operates asynchronously via the event loop, using an 
  implicit Promise to return its result. But the syntax and structure of 
  your code using async functions is much more like using standard 
  synchronous functions.

* What is mocking in Jest?
    Mocking is a technique to isolate test subjects by replacing 
  dependencies with objects that you can control and inspect. A 
  dependency can be anything your subject depends on, but it is 
  typically a module that the subject imports.

*  Continuation-Passing Style (CPS) is the old-school name for how Node.js uses callbacks today. In CPS, a “continuation function” (read: “callback”) is passed as an argument to be called once the rest of that code has been run. This allows different functions to asynchronously hand control back and forth across an application.

* Error First
  There’s really only two rules for defining an error-first callback:

    The first argument of the callback is reserved for an error 
  object. If an error occurred, it will be returned by the first err 
  argument.
    The second argument of the callback is reserved for any successful 
  response data. If no error occurred, err will be set to null and any 
  successful data will be returned in the second argument.



