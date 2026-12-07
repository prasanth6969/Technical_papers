# JavaScript

## 1. Datatypes
JavaScript has 7 primitive types (string, number, bigint, boolean, undefined, null, symbol) and objects (arrays and functions are objects too). Use `typeof` to check a type.
```js
typeof "hi";        // "string"
typeof 10;          // "number"
Array.isArray([]);  // true
```

## 2. Scopes
Scope decides where a variable can be used: global (everywhere), function (inside the function), block (inside `{ }` for `let`/`const`).

## 3. let, var, const
`var` is function-scoped, `let` and `const` are block-scoped. `const` cannot be reassigned, but an object stored in it can still change.
```js
let x = 1; x = 2;          // ok
const y = 1; y = 2;        // TypeError
const o = { n: 1 }; o.n = 2; // ok
```

## 4. Why not use `var`
It ignores block scope, allows silent redeclaration, and causes the loop-closure bug. `let` and `const` avoid all of these.
```js
for (var i = 0; i < 3; i++) setTimeout(() => console.log(i)); // 3 3 3
for (let j = 0; j < 3; j++) setTimeout(() => console.log(j)); // 0 1 2
```

## 5. Why global variables are bad
Any code can change them, so bugs are hard to trace and names can clash. These produces unwanted results.


## 6. Truthy and falsy
Falsy values are `false, 0, -0, 0n, "", null, undefined, NaN`. Everything else is truthy, even `[]`, `{}` and `"0"`.
```js
Boolean(0);   // false
Boolean("0"); // true
Boolean([]);  // true
```

## 7. Function hoisting
Function declarations can be called before they are written. Function expressions and arrow functions cannot.
```js
hello();                      // works
function hello() {}

bye();                        // error
const bye = () => {};
```

## 8. Function without a return statement
It returns `undefined`.
```js
function log(msg) { console.log(msg); }
console.log(log("hi")); // hi, then undefined
```

## 9. Ways of declaring a function
Declaration, expression, arrow, and method shorthand.
```js
function add(a, b) { return a + b; }       // declaration
const sub = function (a, b) { return a - b; }; // expression
const mul = (a, b) => a * b;               // arrow
const obj = { div(a, b) { return a / b; } };   // method
```

## 10. Pass by value and pass by reference
Primitives are copied, so the original is safe. Objects share the same reference, so changing inside a function changes the original.

```js
let score = 10;

function addBonus(points) {
  points = points + 5; // Modifies only the local copy
  console.log("Inside:", points); // 15
}

addBonus(score);
console.log("Outside:", score); // 10 (original is untouched)

```

```js
const user = { name: "Aarav", age: 25 };

function celebrateBirthday(person) {
  person.age += 1; // Modifies the shared object in memory
}

celebrateBirthday(user);
console.log(user.age); // 26 (original object changed!)

```

## 11. Types of loops
1. Standard & Condition-Based Loops
 - for loop
 - while loop
 - do while loop

2. Collection & Object Loops
 - for ..of loop(Iterates directly over the values of iterable objects like Arrays, Strings, Maps, and Sets.)

 - for ..in loop(Iterates over the enumerable property keys (names) of an object. Avoid using this on arrays, as it loops over property names rather than values.)

 - forEach() loop( Executes a callback function once for each array element. Unlike for or for...of, you cannot stop it early with break.)


## 12. Searching MDN (mozilla developer network)
Search "mdn" + the topic (for example `mdn array splice`). Read Syntax, Parameters, Return value, and whether the method changes the original.

## 13. Array methods

| Method | What it does | Changes original? |
|--------|-------------|-------------------|
| push / pop | add / remove at end | yes |
| concat | join arrays | no |
| slice | copy a part | no |
| splice | remove / insert | yes |
| join | array to string | no |
| flat | flatten nested | no |
| find / findIndex | first match / its index | no |
| indexOf / includes | position / exists? | no |
| forEach / filter / map / reduce | loop / select / transform / combine | no |
| sort | order items | yes |

Method Chaining : methods like filter(), map(), and slice() return a brand-new array, you can chain them together sequentially to build clean data 


```js
const a = [1, 2, 3];
a.push(4);                 // [1,2,3,4]
a.pop();                   // [1,2,3]
a.concat([4]);             // [1,2,3,4]  (a unchanged)
a.slice(1, 3);             // [2,3]
a.splice(1, 1);            // removes 2, a = [1,3]
[1, 2].join("-");          // "1-2"
[1, [2, 3]].flat();        // [1,2,3]
[5, 8].find((n) => n > 6);       // 8
[5, 8].findIndex((n) => n > 6);  // 1
[5, 8].indexOf(8);         // 1
[5, 8].includes(5);        // true
[1, 2, 3].filter((n) => n > 1);  // [2,3]
[1, 2, 3].map((n) => n * 2);     // [2,4,6]
[1, 2, 3].reduce((s, n) => s + n, 0); // 6
[10, 9, 1].sort((x, y) => x - y);     // [1,9,10]
```

## 14. String methods
Strings never change. Every method returns a new string.
```js
const s = " Hello ";
s.trim();              // "Hello"
s.toUpperCase();       // " HELLO "
"a,b".split(",");      // ["a","b"]
"hello".slice(0, 2);   // "he"
"hello".includes("ell"); // true
"a-b".replaceAll("-", "/"); // "a/b"
```

## 15. Object methods
`keys`, `values`, `entries` read data without changing it. `Object.assign(target, ...)`, `delete` and property assignment change the object.
```js
const u = { name: "Asha", age: 25 };
Object.keys(u);     // ["name","age"]
Object.values(u);   // ["Asha",25]
Object.entries(u);  // [["name","Asha"],["age",25]]
const copy = { ...u, age: 26 };  // new object
delete u.age;                    // changes u
```

## 16. forEach vs map, filter, reduce
`forEach` is for actions (Doing something wwith each item). `map` transforms, `filter` selects, `reduce` gives one result.
```js
[1, 2].forEach((n) => console.log(n));
[1, 2].map((n) => n * 2);               // [2,4]
[1, 2, 3].filter((n) => n > 1);         // [2,3]
[1, 2, 3].reduce((s, n) => s + n, 0);   // 6
```

## 17. Mutable and immutable methods
Mutable methods change the original (`push`, `pop`, `splice`, `sort`, `reverse`). 
Immutable methods return something new (`map`, `filter`, `slice`, `concat`). Copy before sorting.
```js
const a = [3, 1, 2];
const sorted = [...a].sort(); // a stays [3,1,2]
```

## 18. Error handling (try...catch)
Put risky code in `try`; if it fails, `catch` runs instead of crashing. `finally` always runs.
```js
try { JSON.parse("{bad"); }
catch (e) { console.log(e.message); }
finally { console.log("done"); }
```

## 19. Throwing errors
Use `throw` to stop and report a problem yourself.
```js
function divide(a, b) {
  if (b === 0) throw new Error("Cannot divide by zero");
  return a / b;
}
```

## 20. `throw new Error("msg")` vs `throw "msg"`
`Error` objects carry a message and a stack trace (where it happened). A plain string has neither. Always throw `Error`.
```js
try { throw new Error("x"); } catch (e) { console.log(e.stack); } // has trace
try { throw "x"; }            catch (e) { console.log(e.stack); } // undefined
```

## 21. Reading error messages and stack traces
Read the error type and message first, then the first `at` line in your own file. That line is where it failed; lines below show who called it.
```
TypeError: Cannot read properties of undefined (reading 'city')
    at getCity (/app.js:2:23)    <- crashed here
    at main (/app.js:6:15)       <- called from here
```

## 22. Importance of the catch block
Without `catch`, one error stops the program. An empty `catch` is worse, because it hides the problem. Handle, log, or rethrow.
```js
try { risky(); }
catch (e) { console.error("failed:", e.message); }
```

## 23. Spread operator
`...` copies or merges arrays and objects, and expands an array into arguments. The copy is shallow.
```js
const a = [1, 2], b = [3];
[...a, ...b];            // [1,2,3]
({ ...{ x: 1 }, y: 2 }); // { x:1, y:2 }
Math.max(...a);          // 2
```

## 24. Template literals
Backtick strings that allow `${}` for values and span multiple lines.
```js
const name = "Asha";
console.log(`Hi ${name}, 2 + 3 = ${2 + 3}`);
```

## 25. Default parameters
A parameter gets its default only when the argument is `undefined`.
```js
function greet(name = "Guest") { return `Hi ${name}`; }
greet();      // "Hi Guest"
greet(null);  // "Hi null"
```def

## 26. Destructuring
Unpacking values out of arrays or objects into variables in one line.

```js
const [a, b] = [1, 2];
const { name, age = 18 } = { name: "Asha" };
const { name: userName } = { name: "Ravi" }; // rename
```

## 27. Closures
An inner function remembers the variables of the function it was created in, even after that function ends. This gives private data.You can access that variable later in program.

```js
function counter() {
  let c = 0;
  return () => ++c;
}
const next = counter();
next(); next(); // 1, 2
```

## 28. Arrow functions vs regular functions
Arrow functions are shorter and use `this` from the surrounding code. They have no own `arguments` and cannot be used with `new`.

```js
const add = (a, b) => a + b;
const user = { name: "Ravi", hi() { return this.name; } };
user.hi(); // "Ravi"
```

## 29. `===` vs `==`
`===` compares value and type. `==` converts types first and gives surprises. Always use `===`.
```js
5 == "5";   // true
5 === "5";  // false
0 == false; // true
```

## 30. `value === undefined` vs `!value`
`!value` is also true for `0`, `""`, `false` and `null`, which may be valid values.It better to use value === undefined.
```js
function setVolume(v) {
  if (v === undefined) v = 50; // 0 stays 0
  return v;
}
```

## 31. Array methods chaining
Each method returns a new array, so you can call the next method on it.
```js
const total = [1, 2, 3, 4]
  .filter((n) => n % 2 === 0)  // [2,4]
  .map((n) => n * 10)          // [20,40]
  .reduce((s, n) => s + n, 0); // 60
```

## 32. `null` vs `undefined`
`undefined` means "no value given" (JavaScript sets it).
 `null` means "intentionally empty" (you set it).
```js
let a;          // undefined
let b = null;   // empty on purpose
null === undefined; // false
null == undefined;  // true
```

## 33. `require` and `module.exports`
`module.exports` shares things from a file, and `require` loads them in another file.

```js
// math.js
module.exports = { add: (a, b) => a + b };
// app.js
const { add } = require("./math");
```

## 34. Console methods

JavaScript console methods provide developers with a built-in debugging and inspection toolkit to output messages, visualize complex data, categorize log severity, and measure execution performance directly in the browser DevTools or Node.js terminal,

```js
- console.log() — General-purpose output for values and messages.
- console.error() — Prints error messages in red with a stack trace.
- console.warn() — Prints yellow warning messages for non-breaking issues.
- console.info() — Outputs informational messages (filterable in DevTools).
- console.table() — Displays arrays of objects as clean, sortable tables.
- console.time() / console.timeEnd() — Measures how many milliseconds a block of code takes to run.

```

## 35. Best practices
- Use 2-space indentation and consistent formatting.
- `camelCase` for variables and functions, `PascalCase` for classes, `UPPER_CASE` for constants.
- Use meaningful names; booleans like `isActive`; arrays in plural (`students`).
- Loops: `i` is fine for a simple index, otherwise name the item (`for (const student of students)`).
- `const` by default, `let` when needed, never use `var`.
- Use `===`, small functions, early returns, no unused code, handle errors.

## 36. Passing functions to other functions
In JavaScript, passing a function as an argument to another function works because functions are first-class citizens (treated just like variables, numbers, or objects), where the passed function is called a callback function and the receiving function is called a higher-order function,

```js
// 1. Callback function (the action to perform later)
function sendReceipt(email) {
  console.log(`Receipt sent to ${email}`);
}

// 2. Higher-order function (accepts a function as 'callback')
function processPayment(amount, customerEmail, callback) {
  console.log(`Processing payment of ₹${amount}...`);
  
  // Invoke the passed function on demand once payment finishes
  callback(customerEmail);
}

// Pass 'sendReceipt' WITHOUT parentheses
processPayment(500, "priya@example.com", sendReceipt);
// Output:
// Processing payment of ₹500...
// Receipt sent to priya@example.com

```

## 37. Named vs anonymous functions

Named functions show their name in error traces and can call themselves. Anonymous ones are fine for short callbacks.
```js
function add(a, b) { return a + b; }    // named
[1, 2].map(function (n) { return n; }); // anonymous
```

## 38. Variable number of arguments

Use rest parameters `...args` to collect any number of arguments into an array.
```js
function sum(...nums) { return nums.reduce((s, n) => s + n, 0); }
sum(1, 2, 3); // 6
```

## 39. Debugging strategies
- Read the error message and stack Trace first.
 - Here check the error type like whether it is syntaxerror,typeerror, reference error, rangerror.

  - scan the stack trace top to down look the line numbers and function where its called from.

  - Log variables with labels ({}): Wrap variables in curly braces—console.log({ user, price, total })—so the console prints both the variable's name and its value clearly.

  - Check typeof and undefined
  - comment out code to isolate the bug 
  - use debugger to freeze time.

## References 
- official documentation of JavaScript ```https://developer.mozilla.org/en-US/docs/Web/JavaScript```  

- w3 schools website ```https://www.w3schools.com/js/```  

- Youtube tutorials by Ashay saini ```https://youtube.com/playlist?list=PLlasXeu85E9cQ32gLCvAvr9vNaUccPVNP&si=S3LjjcR9dguwwJDN``` 

- chatgpt