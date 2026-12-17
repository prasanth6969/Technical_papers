# AMA Q&A

## 1. What is the difference between `remove()` and `removeChild()`?
- `remove()` directly removes an element from the DOM without needing its parent.
- `removeChild()` removes a specific child element through its parent. It returns the removed element.

## 2. What happens if we call `await response.json()` on the same response more than once?
- `response.json()` reads the response body and converts JSON data into a JavaScript object.
- A response body can only be read once. Calling it again throws an error because the body is already consumed.

## 3. Why is `value === undefind` better than `!value` in JavaScript?
- value === undefined checks specifically whether a variable has the value undefined or not.
- !value checks for any falsy value, such as undefined, null, 0, false, or "".


## 4. Why do we use a backend in an application?
- A backend handles business logic, database operations, authentication, and data processing.
- It connects the frontend with the database and helps protect sensitive operations from direct browser access.

## 5. How do you export modules using `require` and `module.exports`?
- `module.exports` is used to export functions, objects, or variables from a file in CommonJS.
- `require()` imports the exported functionality into another file.

```javascript
// Export
module.exports = myFunction;

// Import
const myFunction = require("./file");
```

## 6. What is an event listener in JavaScript?
- An event listener waits for events such as clicks, keypresses, or mouse movements.
- We use `addEventListener()` to execute a function when a particular event occurs.

```javascript
button.addEventListener("click", () => {
    alert("Button clicked!");
});
```

## 7. What are the different HTTP methods?
- GET retrieves data, POST creates data, PUT replaces or updates data, and PATCH partially updates data.
- DELETE removes data. These methods define how the client interacts with server resources.

## 8. What is an API?
- API stands for Application Programming Interface. It allows different applications or software systems to communicate.
- For example, a weather application uses an API to get weather information from a server.

## 9. What is a Promise in JavaScript?
- A Promise represents the eventual success or failure of an asynchronous operation.
- It has three states: pending, fulfilled, and rejected. We commonly handle it using `.then()` and `.catch()`.

## 10. What is the difference between `async` and `await`?
- `async` makes a function return a Promise, even if we return a normal value.
- `await` pauses execution inside an async function until a Promise settles, making asynchronous code easier to read.

## 11. What is the difference between an arrow function and a regular function?
- Arrow functions have shorter syntax and do not have their own `this` value.
- Regular functions have their own `this`, depending on how they are called. Arrow functions are commonly used for callbacks.

## 12. What is event bubbling in JavaScript?
- Event bubbling means an event starts from the target element and moves upward through its parent elements.
- For example, clicking a button inside a `div` can trigger click listeners on both the button and the parent `div`.

## 13. What is `preventDefault()`?
- `preventDefault()` stops the browser's default action for an event.
- For example, it can prevent a form from submitting or a link from navigating to another page.

```javascript
form.addEventListener("submit", (event) => {
    event.preventDefault();
});
```

## 14. Is it possible to get a syntax error inside an `except` block?
- Yes, writing invalid Python syntax inside an `except` block causes a `SyntaxError`.
- Python checks the syntax of the entire code before execution, so the block will not run.

## 15. What is a REST API?
- REST API is an API that follows REST architectural principles to allow communication between clients and servers using HTTP.
- It commonly uses methods like GET, POST, PUT, PATCH, and DELETE and uses URLs to identify resources.
