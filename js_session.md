## 1. Arrow Functions vs. Regular Functions

```javascript
// Regular
function add(a, b) {
  return a + b;
}

// Arrow
const add = (a, b) => a + b;
```

| | Regular function | Arrow function |
|---|---|---|
| Syntax | `function name() {}` | `() => {}` |
| `this` | Has its own `this`, set by how it is called | Inherits `this` from the surrounding code |
| Hoisting | Declarations are hoisted (callable before the line) | Not hoisted when stored in `const` |
| `arguments` object | Yes | No (use rest params `...args`) |
| Use as constructor (`new`) | Yes | No |
| Implicit return | No | Yes, when written without `{}` |


### The `this` difference

```javascript
const calculator = {
  a: 10,
  sum: function() {
    console.log(this.a); // Outputs: 10
  }
};
calculator.sum();

```
```
const calculator = {
  a: 10,
  sum: () => {
    console.log(this.a); // Outputs: undefined
  }
};

calculator.sum();

```
### The `arguments` difference
```
function regular() {
  console.log(arguments);          // [1, 2, 3] (array-like)
}
regular(1, 2, 3);

const arrow = () => {
  console.log(arguments);          // ReferenceError (in a module or strict context)
};

const arrowFixed = (...args) => {
  console.log(args);               // [1, 2, 3] (a real array)
};
arrowFixed(1, 2, 3);
```

### The `constructor` difference 
```
function Person(name) {
  this.name = name;
}
const p = new Person("Asha");
console.log(p.name);               // "Asha"

const PersonArrow = (name) => {
  this.name = name;
};
new PersonArrow("Asha");           // TypeError: PersonArrow is not a constructor
```

---

## 2. `===` vs. `==`

- `===` (strict equality) compares **value and type**.
- `==` (loose equality) **converts types first**, then compares.

```javascript
5 === "5"           // false (number vs string)
5 == "5"            // true  (string converted to number)

0 == false          // true
0 === false         // false

"" == 0             // true
null == undefined   // true
null === undefined  // false

NaN == NaN          // false (NaN === NaN is also false)
```

### conversion rules
- Number and String	= Number (string → number)
-  BigInt and String	= BigInt (string → BigInt)
-  Boolean and anything	= Number (boolean → 1 or 0)
-  Object and primitive	= Primitive (object → primitive)


---

## 3. Why `value === undefined` Is Better Than `!value`

`!value` is true for **every falsy value**.

| value | `!value` | `value === undefined` |
|---|---|---|
| `undefined` | true | true |
| `null` | true | false |
| `0` | true | false |
| `""` | true | false |
| `false` | true | false |
| `NaN` | true | false |


### Where `!value` goes wrong

```javascript
function setAge(age) {
  if (!age) {
    return "Age missing";   // wrongly rejects age 0
  }
}
setAge(0);   // "Age missing", but 0 is a valid age
```

```javascript
function greet(name) {
  if (name === undefined)
  { 
    return "No name given";
  }
  return `Hello ${name}`;   // "" and 0 are handled as real values
}
```



---

## 4. Chaining Array Utility Methods

Methods like `filter`, `map`, `sort`, and `reduce` each return a new value that the next method can use, so they can be chained.

```javascript
const orders = [
  { item: "laptop", price: 900, paid: true },
  { item: "mouse", price: 20, paid: false },
  { item: "phone", price: 500, paid: true },
];

const total = orders
  .filter((o) => o.paid)            // keep paid orders
  .map((o) => o.price)              // [900, 500]
  .reduce((sum, p) => sum + p, 0);  // 1400
```

Data flow:

```
orders -> filter -> paid orders -> map -> prices -> reduce -> total
```

| Method | Returns | Purpose |
|---|---|---|
| `map` | New array, same length | Transform each item |
| `filter` | New array, fewer items | Keep matching items |
| `reduce` | Single value | Combine into one result |
| `sort` | The same array, sorted | Order items (**mutates**) |
| `find` | One item or `undefined` | First match |
| `some` / `every` | Boolean | Any / all match |



---

## 5. `null` vs. `undefined`

| | `undefined` | `null` |
|---|---|---|
| Meaning | "No value was assigned" | "Intentionally empty" |
| Set by | JavaScript automatically | You, on purpose |
| `typeof` | `"undefined"` | `"object"` (a historical bug) |

```javascript
let a;                    // undefined (declared, never assigned)
const obj = {};
obj.missing;              // undefined (property does not exist)
function f(x) { return x; }
f();                      // undefined (argument not passed)

let b = null;             // you deliberately say "nothing here"
```

```javascript
null == undefined    // true
null === undefined   // false
```

In callbacks, `null` is used deliberately: `callback(null, result)` means "no error", and `callback("error", null)` means "no result". JavaScript itself uses `undefined` for anything missing.

---

## 6. Importing and Exporting Modules (`require` and `module.exports`)

This is Node's **CommonJS** module system.

### Export one thing

```javascript
// math.js
function add(a, b) { return a + b; }
module.exports = add;
```

```javascript
// main.js
const add = require('./math');
console.log(add(2, 3));   // 5
```

### Export several things (as an object)

```javascript
// utils.js
function readCsv() { /* ... */ }
function writeJson() { /* ... */ }
module.exports = { readCsv, writeJson };
```

```javascript
// main.js
const { readCsv, writeJson } = require('./utils');   // destructuring
```

### Modern alternative: ES Modules

```javascript
// math.mjs  (or "type": "module" in package.json)
export function add(a, b) { return a + b; }
```

```javascript
import { add } from './math.mjs';
```

| System | Syntax | Typical use |
|---|---|---|
| CommonJS | `require` / `module.exports` | Default in Node |
| ES Modules | `import` / `export` | Newer standard, also used in browsers |



### import vs require

| | `import` (ES modules) | `require` (CommonJS) |
|---|---|---|
| **Standard** | Official JavaScript standard | Node.js's original system |
| **Where it works** | Browsers and Node | Node only |
| **Export syntax** | `export` / `export default` | `module.exports` / `exports` |
| **Loading** | Static, analyzed before the code runs | Dynamic, runs when the line executes |
| **Position** | Must be at the top level of the file | Can be anywhere, even inside `if` or functions |
| **Loading style** | Asynchronous | Synchronous |
| **Strict mode** | Always on | Off unless you add it |
