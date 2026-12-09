## PROMISES

### What is a promise ?

- A Promise is an object that represents the eventual result of an asynchronous operation either a value (success) or an error (failure)
- promises fix the both call back hell by flatten the nesting and inversion of control by using `.then` handler.


### How to create new proomise ?

- we create promise by using new keyword.
- promise creations need two functions that is resolve and reject.

**Syntax :**

```
const promise = new Promise(function (resolve, reject) {
  // do async work here
  const success = true;
  if (success) {
    resolve('Order created');   // fulfilled with this value
  } else {
    reject(new Error('Something went wrong'));   // rejected with this error
  }
});

```

### Different states of a Promise -pending, fulfilled, rejected

- **pending state -** This is initial state in this state the timer or fetching is in progress.

- **fulfiled -** This state means the operation or fetching has been done without any erors also it return promise object as result.

- **rejected -** If any error occurs in fetching or api calls the promise will be rejected and throws an error.

### How to consume a promise 

- We can use promise with `.then()` for success and `.catch()` to catch and log errors.

**Example**

```
const promise = createOrder(['shoes']);

promise
  .then(function (orderId) {
    console.log('Order ID:', orderId);
  })
  .catch(function (err) {
    console.log('Error:', err.message);
  });

```

### promise chaining 

- we use this promise chaining to overcome the issues created by call back like inversion of control and callback hell.

- by using .then return a promise object as input to other callback functions.

- If you return a promise, the chain waits for it. 

```
createOrder(cart)
  .then(function (orderId) {
    console.log(orderId);
    return orderId;                  // passed to the next .then
  })
  .then(function (orderId) {
    return makePayment(orderId);     // returns a promise: chain waits
  })
  .then(function (paymentInfo) {
    console.log(paymentInfo);
  });

``` 

### How to handle errors in a promise chain using .catch 

- .catch() handles a rejection from any earlier step in the chain. 
- When a promise rejects, the chain skips all .then() handlers until it reaches a .catch. 
- .catch() catches the error and prints.

```
createOrder(cart)
  .then(orderId => makePayment(orderId))
  .then(paymentInfo => console.log(paymentInfo))
  .catch(err => console.log(err.message));   // handles errors from all steps above

```
In above if first step fails the catch will execute but it never returns back to step 2 so its better to declare catch after every block.

```
createOrder(cart)
  .then(orderId => makePayment(orderId))
  .catch(err => console.log(err.message));   // handles errors from all steps above
  .then(paymentInfo => console.log(paymentInfo))
  

```
### The finally block 

- .finally() runs whether the promise was fulfilled or rejected. 

- It doesn't recieves any arguments just runs whatever happens this is like acknowlegment

**Example**

```
fetchData()
  .then(data => console.log(data))
  .catch(err => console.log(err.message))
  .finally(() => hideSpinner());   // always runs

```  

###  An error thrown inside .then when there is a .catch 

- If error happend inside .then the callback auutomatically throw error into .catch block.
- In simple words it doesnt throws  the error like uncaught in browser.

```
Promise.resolve('ok')
  .then(value => {
    throw new Error('Boom');        // becomes a rejection
  })
  .then(() => console.log('skipped'))
  .catch(err => console.log(err.message));   // prints: error message

``` 

### An error thrown inside .then when there is NO .catch

- The promise stays rejected and nobody handles it. This is an unhandled promise rejection.
- This will cause an error in browser like "Uncaught (in promise) Error:" 
- The program crashes with the error.

```
Promise.resolve('ok').then(() => { throw new Error('Boom'); });
// no .catch: unhandled rejection

``` 

### Why .catch goes toward the end of the chain 

- .catch only handles errors from the promises above it. It cannot catch errors from .then handlers that come after it.  

- Put .catch at the end to cover the whole chain. 

- Put it in the middle only when you deliberately want to recover from one step and then continue 

**example** 

```
// Placed in the middle:
createOrder(cart)
  .catch(err => console.log(err.message))   // only covers createOrder
  .then(orderId => makePayment(orderId))    // an error here is NOT caught
  .then(info => console.log(info));         // unhandled rejection

// Placed at the end:
createOrder(cart)
  .then(orderId => makePayment(orderId))
  .then(info => console.log(info))
  .catch(err => console.log(err.message));  // covers every step above

``` 

### Consuming multiple promises by chaining 

- Chaining runs promises one after another (sequentially). Use it when each step needs the result of the previous one.

- The total time is the sum of time of all steps.

```
getUser(id)
  .then(user => getOrders(user.id))
  .then(orders => getOrderDetails(orders[0].id))
  .then(details => console.log(details))
  .catch(err => console.log(err.message));

``` 

### Consuming multiple promises with Promise.all 

- If the steps do not depend on each other Use `Promise.all`
- we can pass the array of API's it runs all promises parallely
and waits for all of them.
- slowest time of api will be considered for this promise.all

```
const p1 = Promise.resolve(10);
const p2 = 42; // Non-promises are treated as resolved values
const p3 = new Promise((resolve) => {
  setTimeout(() => resolve('Done'), 1000);
});

Promise.all([p1, p2, p3])
  .then((values) => {
    console.log(values); // Output after 1s: [10, 42, 'Done']
  })
  .catch((error) => {
    console.error('Failed:', error);
  });


```

### Error handling when using promises 
- by using .catch at end of promises while using .then

```
fetch('https://example.com')
  .then((response) => {
    if (!response.ok) {
      throw new Error(`HTTP Error: ${response.status}`);
    }
    return response.json(); // Must return the promise to keep the chain connected
  })
  .then((data) => {
    console.log('Data received:', data);
  })
  .catch((error) => {
    console.error('Promise chain failed:', error.message);
  })
  .finally(() => {
    console.log('Cleanup complete');
  });

```
- We can use try / catch with async await block.

```
async function fetchUserProfile(userId) {
  try {
    const response = await fetch(`https://example.com{userId}`);

    // fetch() only rejects on network failures, not HTTP 404/500 statuses
    if (!response.ok) {
      throw new Error(`HTTP Error: ${response.status}`);
    }

    const userData = await response.json();
    return userData;
  } catch (error) {
    console.error('Failed to load profile:', error.message);
    return null; // Return a safe fallback or rethrow the error
  } finally {
    console.log('Cleanup: Stop loading indicator');
  }
}

``` 

### Why error handling is the most important part of using a promise 

- Async failure are normal while fetching or making Api requests or may be network fails.
- without error handling user cannot know whats happening and its doesn't display any message
- That why we need to handle errors and display the error message.
- In modern node.js environments would crash and stops the program in that cases we need to handle errors.


### How to promisify an asynchronous callbacks based functions.

- Promisify means wrapping a callback functions in promise by new promise object so it returns promise we can use .then, .catch and chaining instead of nesting callbacks. 

**setTimeout** 
```
// settimeout never fails so we use only resolve method in propmise

function delay(ms) {
  return new Promise(function (resolve) {
    setTimeout(resolve, ms);
  });
}

delay(2000)
  .then(() => console.log("2 seconds passed"));

```  

**fs.readFile**
- Node callback ussually follow the error-first rule so that we use err in `callback(err,data)`

```
const fs = require("fs");

function readFilePromise(path) {
  return new Promise(function (resolve, reject) {
    fs.readFile(path, "utf8", function (err, data) {
      if (err) {
        reject(err);      // failure
      } else {
        resolve(data);    // success
      }
    });
  });
}

readFilePromise("notes.txt")
  .then(text => console.log(text))
  .catch(err => console.log("Could not read file:", err.message));

```

### Promise based function 

**Promise.resolve(value)** 
- It creates a promise that is already fulfilled with value.
- we pass this value to another callback in chaining or to result.

```
Promise.resolve(42).then(v => console.log(v));   // 42

``` 
**Promise.reject(error)**
- It creates a promise that is already rejected with error object.
- We can take this error by using .catch() to log the error message.

```
Promise.reject(new Error("Nope"))
  .catch(err => console.log(err.message));   // Nope

```  

**Promise.all([promises])**

- It runs all the promises in parallel and waits for all of them to be fulfilled.
- The result is an array of values, in the same order as the input promises.
- If any one promise is rejected, the whole thing is rejected immediately, and we can catch that error using .catch().


```
const p1 = Promise.resolve(1);
const p2 = Promise.resolve(2);
const p3 = Promise.resolve(3);

Promise.all([p1, p2, p3])
  .then(values => console.log(values))   // [1, 2, 3]
  .catch(err => console.log(err.message));

```

**Promise.allSettled([promises])**

- It waits for all the promises to finish, whether they are fulfilled or rejected.
- It never rejects. The result is an array of objects, one for each promise.

```
Promise.allSettled([Promise.resolve("ok"), Promise.reject(new Error("bad"))])
  .then(results => console.log(results));

// [
//   { status: "fulfilled", value: "ok" },
//   { status: "rejected", reason: Error: bad }
// ]
```


**Promise.any([promises])**

- It returns the first promise that is fulfilled. Rejected promises are ignored.
- If all the promises are rejected, then it is rejected with an AggregateError.(array of errors[err1,err2,err3])


```
const p1 = new Promise((resolve, reject) => {
  setTimeout(() => reject(new Error("p1 failed")), 1000);
});

const p2 = new Promise((resolve) => {
  setTimeout(() => resolve("p2 success"), 2000);
});

const p3 = new Promise((resolve) => {
  setTimeout(() => resolve("p3 success"), 3000);
});

Promise.any([p1, p2, p3])
  .then(value => console.log(value))    
  .catch(err => console.log(err.message));

```
Above example p1 fails but it ignores and then p2 will be success.


**Promise.race([promises])**

- It returns the first promise that is settled, whether it is fulfilled or rejected.

- It is commonly used to add a timeout to a slow request.

```
const p1 = new Promise((resolve) => {
  setTimeout(() => resolve("p1 done"), 2000);
});

const p2 = new Promise((resolve) => {
  setTimeout(() => resolve("p2 done"), 1000);
});

Promise.race([p1, p2])
  .then(value => console.log(value))     // p2 done
  .catch(err => console.log(err.message));
```

p2 finishes in 1 second, before p1, so p2 wins in race no matter what the result.


## References 

- MDN web docs https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Async_JS

-  w3 schools website  https://www.w3schools.com/js/ 

- Youtube tutorials by "Akshay Saini" https://youtu.be/78Homn79Qsk?si=H0V68XuBEYFIckKN 

- chatgpt




