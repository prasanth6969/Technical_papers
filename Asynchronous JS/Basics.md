## ASynchronous JavaScript

### 1.How JavaScript Executes Code

- Javascript is single-threaded it can do only one thing at a time. Everything runs inside an Execution Context.

- When a program starts, the JS engine creates a Global Execution Context in two phases:

 - 1. Memory creation phase: variables are set to undefined and function declarations are stored in memory.
- 2. Code execution phase: the code runs line by line, and values are assigned.  

### Difference between Synchronous vs Asynchronous

- **Synchronous** - In this code runs line by line and each line waits for the previous line finishes.
- **Asynchronous** - In this we can add timers , api calls and file reads those will happen in bacground and its doesnt wait for their reponses. After reponses came whenever call stack is free then execute the reponses.
```
console.log('Start');
setTimeout(() => console.log('Timer done'), 2000);
console.log('End'); //output : start, end ,timer done
```  

### What are the ways to make the code Async?

- **Timers**: setTimeout, setInterval.

- **Event listeners** : button.addEventListener('click', handler). The handler runs later, when the event happens.

- **Callbacks**: pass a function to be called when work finishes, for example fs.readFile(path, callback).

- **Promises** : an object that represents a future result or response.

- **async / await**: cleaner syntax built on top of Promises.

### What are Web Browser APIs?

- The JS engine only knows the core language like variables, functions, objects. It has no built-in timer, network, or DOM. The browser provides these extra features and exposes them to JavaScript through the window object. They are called Web APIs. 
 
Examples :
- setTimeout/setInterval 
- fetch
- Dom api like document.getElementById and event listeners

### The Event Loop

- The event loop is the mechanism that lets single-threaded JavaScript handle async work like this will continously monitors call stack and microtask queue and executes tasks.

- **call stack** - where code runs
- **Web APIs** - where timers, network requests, and similar   work happen.
- **callback Queue** - Holds callbacks from timers and events.
- **Microtask Queue** - Holds callbacks from Promises (.then, .catch, .finally) (High priority).


### Callback Hell 

- A callback is a function passed to another function to be called later. When async steps depend on each other, callbacks get nested one inside other.

```
createOrder(cart, function (orderId) {
  proceedToPayment(orderId, function (paymentInfo) {
    showOrderSummary(paymentInfo, function () {
      updateWalletBalance();
    });
  });
});

```
This shape is known as pyramid of doom.
- hard to read and maintain
- error handling must be repeated at every level.

### Inversion of control 

- Normally the control of program in our hand but if you observe call back hell the control of functions depends on other functions we dont know the execution happens or not this is known as inversion of control.

**Trust Issues :**

- call your callback at all (it might never call it),
- call it only once (it might call it twice, so the user is charged twice),
- call it with the right arguments,
- call it at the right time.

## References 

- MDN web docs https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Async_JS

-  w3 schools website  https://www.w3schools.com/js/ 

- Youtube tutorials by "Akshay Saini" https://youtu.be/78Homn79Qsk?si=H0V68XuBEYFIckKN 

- chatgpt