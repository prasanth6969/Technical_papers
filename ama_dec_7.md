# AMA Q&A

## 1. What is the difference between Number() and parseInt()?

`Number()` converts the entire value into number and gives **NaN** if any part is invalid.
`parseInt()` reads from the left, stops at the first invalid character, and drops decimals.

```js
Number("42");        // 42
Number("42px");      // NaN   (whole string must be a number)
parseInt("42px");    // 42    (stops at "p")
```


## 2. What is scope in JavaScript?

Scope means where a variable can be used Inner code can read outer variables, but outer code cannot read inner ones.

- **Global scope:** usable everywhere.
- **Function scope:** usable only inside that function.
- **Block scope:** `let` and `const` inside `{ }` are usable only inside it.

```js
const app = "shop";               // global

function checkout() {
  const tax = 18;                 // function scope
  if (true) {
    const discount = 5;           // block scope
    console.log(app, tax, discount);
  }
  console.log(discount);          // ReferenceError
}
```


## 3. What is the use of the `word-spacing` property?

It is a CSS property that sets the space between words.

```css
p { word-spacing: normal; }   /* default */
p { word-spacing: 10px; }     /* more space between words */

```

## 4. What is the use of the viewport?

The viewport is the visible area of the page on the user's screen. The viewport meta tag makes a page fit the device width, so it looks right on mobiles.

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```
Without it, a phone shows a zoomed-out desktop layout.





## 5. How do we join multiple values in console.log without +?

Use commas, a template literal, or format specifiers.

```js
const name = "Asha";
const age = 25;

console.log("Name:", name, "Age:", age);        // commas (spaces added)
console.log(`Name: ${name}, Age: ${age}`);      // template literal
```


## 6. What is the difference between forEach and map?

**forEach** just runs a function for each item and returns undefined. 
**map** returns a new array of the results.

```js
const nums = [1, 2, 3];

nums.forEach((n) => console.log(n));   // prints 1 2 3, returns undefined

const doubled = nums.map((n) => n * 2);
console.log(doubled);                  // [2, 4, 6]
```


## 7. What is the difference between `filter` and `reduce`?

**filter** keeps only the items that pass a test and returns an array. 
**reduce** combines all items into one value.

```js
const nums = [1, 2, 3, 4, 5];

nums.filter((n) => n % 2 === 0);        // [2, 4]    (array)
nums.reduce((sum, n) => sum + n, 0);    // 15   (single value)
```


## 8. Which loop runs at least once, no matter what the condition is?

The **`do...while`** loop. It runs the body first and checks the condition after.

```js
let i = 10;

do {
  console.log("runs once");   // printed even though i < 5 is false
  i++;
} while (i < 5);

while (i < 5) {
  console.log("never runs");  // condition checked first
}
```


## 9. List some string methods in JavaScript

Strings never change; every method returns a new string.

```js
const s = "  Hello World  ";

s.length;                      // 15
s.trim();                      // "Hello World"
s.toUpperCase();               // "  HELLO WORLD  "
s.toLowerCase();               // "  hello world  "
"Hello".charAt(1);             // "e"
"Hello".at(-1);                // "o"
"Hello".slice(1, 3);           // "el"
"Hello".substring(2);          // "llo"
"Hello".indexOf("l");          // 2
"Hello".includes("ell");       // true
"Hello".startsWith("He");      // true
"Hello".endsWith("lo");        // true
"a,b,c".split(",");            // ["a", "b", "c"]
"a-b-c".replace("-", "+");     // "a+b-c"  (first match)
"a-b-c".replaceAll("-", "+");  // "a+b+c"               
"Hi".concat(" there");         // "Hi there"
```


## 10. What are Higher Order Functions?

A higher order function is a function that **takes another function as an argument** or **returns a function**. `map`, `filter`, `reduce` and `forEach` are examples.

```js
// takes a function
[1, 2, 3].map((n) => n * 2);          // [2, 4, 6]


// returns a function
const multiplyBy = (factor) => (n) => n * factor;
const triple = multiplyBy(3);
triple(5);                            // 15
```


## 11. What is a rest parameter?

A rest parameter (...) lets a function accept an indefinite number of arguments and gathers them into a single real array,

```js
function sum(...numbers) {
  return numbers.reduce((total, n) => total + n, 0);
}
sum(1, 2, 3, 4);        // 10

```

## 12. Explain exception handling

Exception handling lets a program deal with errors instead of crashing. Put risky code in `try`, handle the error in `catch`, and use `finally` for code that must always run. Use `throw` to raise your own error.

```js
function divide(a, b) {
  if (b === 0) throw new Error("Cannot divide by zero");
  return a / b;
}

try {
  console.log(divide(10, 0));
} catch (error) {
  console.log("Error:", error.message);   // Error: Cannot divide by zero
} finally {
  console.log("Always runs");
}
```


## 13. What are truthy and falsy values?

Every value acts as `true` or `false` in a condition. There are 8 falsy values; everything else is truthy.

```js
// Falsy
false, 0, -0, 0n, "", null, undefined, NaN

// Truthy (some surprises)
Boolean("0");     // true
Boolean("false"); // true
Boolean([]);      // true
Boolean({});      // true
Boolean(-1);      // true
```

```js
if ("hello") console.log("runs");   // truthy
if (0) console.log("never runs");   // falsy
```

## References ##
- MDN web docs
- Google
- JS technical paper 