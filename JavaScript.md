# JavaScript Technical Cheat Sheet  
## 1. Different Datatypes in JavaScript
### 1.1 Primitive Datatypes
* **String** → `"Rama"`
* **Number** → `10`, `3.14`
* **Boolean** → `true`, `false`
* **Null** → intentional empty value
* **Undefined** → variable declared but not assigned
* **Symbol** → unique identifiers
* **BigInt** → very large integers (e.g., `100n`)
### 1.2 Non-Primitive Datatypes
* **Object**
* **Array**
* **Function**
* **Date**
* **Map / Set**
---
## 2. Scopes in JavaScript 

| Scope Type      | Definition | Created By | Accessible Where? |
|------------------|------------|------------|--------------------|
| **Global Scope** | Variables available everywhere in the program | Declaring outside any function or block | Anywhere in the script |
| **Function Scope** | Variables limited to the function | `var` inside a function | Only inside that function |
| **Block Scope** | Variables limited to a block `{ }` | `let` and `const` | Only inside the block they are declared in |

**Example:**

```js
if (true) {
  let a = 10;     // block scope
  var b = 20;     // function/global scope
}

console.log(b); // Works  
console.log(a); // Error: a is not defined
```
---
## 3. Difference Between let, var, and const

| Keyword | Scope           | Reassignable? | Redeclarable? | Hoisted?                          |
|---------|------------------|----------------|----------------|-------------------------------------|
| `var`   | Function scope   | Yes            | Yes            | Yes (initialized as undefined)      |
| `let`   | Block scope      | Yes            | No             | Yes (but not initialized)           |
| `const` | Block scope      | No             | No             | Yes (but not initialized)           |

---
## 4. Why We Must Not Use var
**Reasons:**
- var ignores block scope → leads to bugs
- var can be redeclared → accidental overwrites
- var is hoisted and initialized as undefined
- Less predictable and harder to maintain
  
**Example :**
```js
if (true) {
  var x = 10;
}
console.log(x);  // 10 (unexpected)
```
---
## 5. Why Using Global Variables Is Bad
- They can be modified from anywhere → difficult to debug
- High chance of naming conflicts
- Increase memory usage (stay in program until page closes)
- Break modularity and reusability
- Make programs harder to test
  
**Example :**
```js
globalCount = 0; // global variable

function increment() {
  globalCount++; // any function can change it
}
```
---
## 6.Truthy and Falsy Values in JavaScript
In JavaScript, any value can be treated as **true** or **false** when used in a boolean context (like `if` statements).  
Values that behave like `true` are **truthy**, and values that behave like `false` are **falsy**.
### 6.1 Truthy Values in JavaScript
Anything not falsy is considered **truthy**.
| Truthy Value      | Description                  |
|-------------------|------------------------------|
| `true`            | Boolean true                 |
| `"hello"`         | Non-empty string             |
| `" "`             | Space string                 |
| `1`, `2`, `3`     | Any non-zero number          |
| `[]`              | Empty array                  |
| `{}`              | Empty object                 |
| `function(){}`    | Any function                 |
| `Infinity`        | Positive or negative infinity |

**Example :**
```js
if ("hello") {
  console.log("This will run");
}
```
### 6.2 Falsy Values in JavaScript
There are **only 8 falsy values**:

| Falsy Value | Description |
|-------------|-------------|
| `false` | Boolean false |
| `0` | Number zero |
| `-0` | Negative zero |
| `0n` | BigInt zero |
| `""` | Empty string |
| `null` | No value |
| `undefined` | Variable not assigned |
| `NaN` | Not a number |

**Example :**
```js
if (0) {
  console.log("Will not run");
}
```
---
## 7. JavaScript Hoisting  
Hoisting is a JavaScript mechanism in which **variable and function declarations are moved to the top of their scope** during the memory creation phase of the Execution Context.  
Because of hoisting, you can sometimes use variables or functions **before they are written in code**.  
Understanding hoisting helps avoid runtime errors and unexpected behavior.
### 7.1 Function Declaration Hoisting
Function declarations are **fully hoisted**.  
This means JavaScript moves the *entire function* (name + body) to the top of the scope.

**Example :**
```js
sayHello();  // Works!

function sayHello() {
  console.log("Hello!");
}
```
### 7.2 Function Expression Hoisting
Function expressions are not fully hoisted.
Only the variable is hoisted, not the assigned function.

**Example :**
```js
greet();  //  Error: greet is not a function
var greet = function() {
  console.log("Hi!");
};
```
Why- Memory phase stores: greet → undefined
Calling an undefined variable as a function throws an error.

### 7.3 Arrow Function Hoisting
Arrow functions behave exactly like function expressions.

**Example :**
```js
hello();  //  Error
const hello = () => {
  console.log("Hello");
};
```
Why- const hello is hoisted but not initialized, causing a Temporal Dead Zone error.

| Type of Function       | Hoisted?        | Can Call Before Definition? |
|------------------------|-----------------|------------------------------|
| Function Declaration   | Yes (fully)     |  Yes |
| Function Expression    | Variable only   |  No |
| Arrow Function         | Variable only   |  No |

---
## 8. What Happens When a Function Does Not Have a Return Statement?

If a function does not explicitly return a value, JavaScript automatically returns **undefined**.

 **Example :**
```js
function demo() {
  console.log("No return here");
}
console.log(demo()); // Output: undefined
```
---
## 9. Different Ways of Declaring a Function
### 1 Function Declaration
```js
function greet() {
  console.log("Hello");
}
```
### 2. Function Expression
```js
const greet = function() {
  console.log("Hello");
};
```
### 3. Arrow Function
```js
const greet = () => {
  console.log("Hello");
};
```
### 4. Anonymous Function (Often used in callbacks)
```js
setTimeout(function() {
  console.log("Delayed");
}, 1000);
```
### 5. Immediately Invoked Function Expression (IIFE)
```js
(function() {
  console.log("IIFE executed");
})();
```
---
## 10. Pass by Value and Pass by Reference
### 10.1 Pass by Value (Primitive types)
A copy of the value is passed. Changing it does not affect original.

**Example :**
```js
let a = 10;
function change(x) {
  x = 20;
}
change(a);
console.log(a); // 10 (unchanged)
```
### 10.2 Pass by Reference (Objects & Arrays)
A reference to the original value is passed.

**Example :**
```js
let obj = { name: "Hima" };
function update(o) {
  o.name = "Updated";
}
update(obj);
console.log(obj.name); // "Updated"
```
---
## 11.popular array utility methods - add codeblocks and mention mutable/immutable
### 11.1 Basic Array Methods Table

| Method | Description | Mutable / Immutable | Example |
|--------|-------------|---------------------|----------|
| **pop()** | Removes the last element and returns it | **Mutable** |  let arr = [1,2,3]; arr.pop(); // [1,2]  |
| **push()** | Adds one or more elements at the end | **Mutable** | let arr = [1,2]; arr.push(3);  // [1,2,3] |
| **concat()** | Combines arrays and returns a new one | **Immutable** | let a = [1]; let b = [2]; a.concat(b); //[1,2] |
| **slice()** | Returns a shallow copy (portion) of the array | **Immutable** |let arr = [1,2,3,4]; arr.slice(1,3); //[2,3] |
| **splice()** | Removes/replaces/adds elements at specific index | **Mutable** |let arr = [1,2,3,4]; arr.splice(1,2); //[1,4]|
| **join()** | Converts array to string with a separator | **Immutable** | [1,2,3].join('-');  // "1-2-3" |
| **flat()** | Flattens nested arrays | **Immutable** | [1,[2,[3]]].flat(2);  // [1,2,3] |

### 11.2.Array Finding Methods

| Method | Description | Mutable / Immutable | Example |
|--------|-------------|---------------------|----------|
| **find()** | Returns the first element that matches a condition | **Immutable** | ```js\n[1,2,3].find(x => x > 1); // 2\n``` |
| **indexOf()** | Returns index of a value (or -1 if not found) | **Immutable** | ```js\n[1,2,3].indexOf(2); // 1\n``` |
| **includes()** | Checks if an element exists | **Immutable** | ```js\n[1,2,3].includes(2); // true\n``` |
| **findIndex()** | Returns index of first matching element | **Immutable** | ```js\n[1,2,3].findIndex(x => x > 2); // 2\n``` |

### 11.3 Array Higher Order Functions

| Method | Description | Mutable / Immutable | Example |
|--------|-------------|---------------------|----------|
| **forEach()** | Executes a function on each element | **Mutable?** → Doesn't return new array, but can modify external data | ```js\n[1,2,3].forEach(x => console.log(x));\n``` |
| **filter()** | Returns new array with elements that pass a test | **Immutable** | ```js\n[1,2,3].filter(x => x > 1); // [2,3]\n``` |
| **map()** | Returns new array after applying transformation | **Immutable** | ```js\n[1,2,3].map(x => x * 2); // [2,4,6]\n``` |
| **reduce()** | Reduces array to a single value | **Immutable** | ```js\n[1,2,3].reduce((a,b) => a+b, 0); // 6\n``` |
| **sort()** | Sorts array in-place | **Mutable** | ```js\nlet arr = [3,1,2];\narr.sort(); // arr → [1,2,3]\n``` |

### 11.4 Advanced: Method Chaining

| Concept | Description | Example |
|---------|-------------|----------|
| **Array Method Chaining** | Using multiple array methods in sequence | ```js\nlet result = [1,2,3,4,5]\n  .filter(x => x % 2 === 0)   // [2,4]\n  .map(x => x * 10)          // [20,40]\n  .join(',');                // "20,40"\n``` |

Explanation:  
Chaining allows writing powerful transformations in a compact and readable way.

---




