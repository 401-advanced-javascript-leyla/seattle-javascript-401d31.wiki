* Node.js core API is based on **asynchronous** **event-driven** 
  architecture in which certain kind of objects called _emitter_s 
  periodically emit events that cause listener objects to be called.
* All objects that emit events are members of EventEmitter class. These 
  objects expose an eventEmitter.on() function that allows one or more 
  functions to be attached to named events emitted by the object.
    When the EventEmitter object emits an event, all of the functions 
  attached to that specific event are called synchronously. All values 
  returned by the called listeners are ignored and will be discarded.

* By default, all listeners attached to a particular event object are called by the **EventListener** object synchronously in the order in which they are registered or attached to the event object.

* If we want to break that flow and switch to asynchronous mode then we can use `setImmediate()` or `process.nextTick()` methods

`const EventEmitter = require('events');`
`class MyEmitter extends EventEmitter {}`
`const myEmitter = new MyEmitter();`
`myEmitter.on('event', function(a, b) {`
  `setImmediate(() => {`
    `console.log('this happens asynchronously');`
  `});`
  `function cb(){`
    `console.log('processed in next iteration',a,b);`
  `}`
  `process.nextTick(cb)`
  `console.log('processed in first iteration',a,b);`
`});`
`myEmitter.emit('event', 'Technoetics', 'Club');`
`/**`
 `* Output of the above Program:`
 `* processed in first iteration Technoetics Club`
 `* processed in next iteration Technoetics Club`
 `* this happens asynchronously`
 `*/`
    As we can see from the output of the above program, the nextTick 
  is called in the iteration after the task of displaying 1st log 
  statement is executed and then in the next cycle of picking up event 
  from event loop task defined in process.nextTick() is called while 
  setImmediate allows running some task asynchronously.

* The listener can be invoked only once using eventEmitter.once() 
  method while every time the event is emitted using eventEmitter.on() 
  method

***

### Event-Driven Programming in Node.js
* Event-Driven Programming is a logical pattern that we can choose to 
  confine our programming within to avoid issues of complexity and 
  collision.
*  Event Handler:  An Event Handler is a callback function that will 
  be called when an event is triggered.
* Main Loop: A Main Loop listens for event triggers and calls the 
  associated event handler for that event.

* We access the EventEmitter class through the events module. Once 
  imported we’ll need to create a new object from the class to start 
  using it.
`const EventEmitter = require('events').EventEmitter;`
`const myEventEmitter = new EventEmitter;`

* Removing Listeners
    To remove event listeners in EventEmitter we can use the 
  removeListener or removeAllListeners method.
    *  It’s important to note that in the EventEmitter that comes 
  built-in with Node you must pass a reference to the exact function 
  you wish to remove when using the removeListener method. This means 
  wherever you wish to remove the event, you’ll need to make sure the 
  function is able to be referenced from that place in your code. For 
  this reason it is often best to name your event handling functions 
  and declaring them before you register the event listener, as 
  opposed to leaving them anonymous.

* Object Oriented Programming + Event-Driven Programming
    The Object Oriented approach promotes the idea that all behavior 
  of individual unit (or object) be handled from code within that 
  unit. Using this approach, applications are built with many 
  different units that all speak to and interact with each other.
    By registering event listeners we can actually reverse the flow of 
  communication between our objects. Rather than on object needing to 
  reach inside another object to trigger a function, our objects can 
  just emit events and whichever objects are listening to those event 
  will process it in the way they have been told to. The source of an 
  objects behavior is now entirely contained within itself, rather 
  than needing to be accessed by external objects.


*Let’s imagine we have a hungry alligator, represented by the gator class. Using a non-event-driven approach, the process of eating for our alligator looks like this: 

`class Food {`
  `constructor(name) {`
    `this.name = name;`
  `}`

  `becomeEaten() {`
    `return 'I have been eaten.';`
  `}`
`}`

`var bacon = new Food('bacon');`

`class gator {`
  `eat() {`
    `bacon.becomeEaten();`
  `}`
`}`
In this example, our gator had to access the methods inside of Food in order to eat. This is a lot of work for our lazy gator so we’re going to make things easier for him.

`const EventEmitter = require('events').EventEmitter;`
`const myGatorEvents = new EventEmitter;`

`class Food {`
  `constructor(name) {`
    `this.name = name;`
    `// Become eaten when gator emits 'gatorEat'`
    `myGatorEvents.on('gatorEat', this.becomeEaten);`
  `}`

  `becomeEaten(){`
    `return 'I have been eaten.';`
  `}`
`}`

`var bacon = new Food('bacon');`

`const gator = {`
  `eat() {`
    `myGatorEvents.emit('gatorEat');`
  `}`
`}`














