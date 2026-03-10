# JavaScript Phase 1 — Complete Deep Dive
> For programmers who already know C, C++, Java, or Python

---

## Table of Contents
1. [var / let / const — Scoping & Hoisting](#1-var--let--const)
2. [Dynamic Typing & Type Coercion](#2-dynamic-typing--type-coercion)
3. [== vs ===](#3--vs-)
4. [Prototype-Based Inheritance](#4-prototype-based-inheritance)
5. [Functions as First-Class Citizens](#5-functions-as-first-class-citizens)
6. [null vs undefined vs NaN](#6-null-vs-undefined-vs-nan)
7. [Truthy & Falsy Values](#7-truthy--falsy-values)
8. [Data Types](#8-data-types)
9. [Operators](#9-operators)
10. [Control Flow](#10-control-flow)
11. [Arrays](#11-arrays)
12. [Objects](#12-objects)
13. [Template Literals](#13-template-literals)
14. [Destructuring](#14-destructuring)
15. [Spread & Rest Operators](#15-spread--rest-operators)
16. [typeof & instanceof](#16-typeof--instanceof)

---

## 1. `var` / `let` / `const`

This is one of the most important and confusing parts of JavaScript. There are **three ways** to declare a variable. Coming from C/Java, you're used to one.

### The Simple Rule First:
| Keyword | Re-declarable | Re-assignable | Scope |
|---|---|---|---|
| `var` | ✅ Yes | ✅ Yes | Function scope |
| `let` | ❌ No | ✅ Yes | Block scope |
| `const` | ❌ No | ❌ No | Block scope |

---

### 1.1 `let` — Your Default Choice

Think of `let` like variable declarations in C/Java. It's **block-scoped**, which means it lives inside the nearest `{}` block.

```javascript
let x = 10;

if (true) {
    let x = 20;       // This is a DIFFERENT x, scoped to this if-block
    console.log(x);   // 20
}

console.log(x);       // 10 — original x is untouched
```

Compare this to Java — same behavior as declaring `int x` inside a block.

---

### 1.2 `const` — For Values That Don't Change

`const` means you cannot **reassign** the variable. It does NOT mean the value is immutable.

```javascript
const age = 25;
age = 26;             // ❌ TypeError: Assignment to constant variable

// BUT — with objects and arrays, the contents CAN change:
const person = { name: "Alice" };
person.name = "Bob";  // ✅ This works fine!
person = {};          // ❌ This fails — you can't reassign the variable itself

const nums = [1, 2, 3];
nums.push(4);         // ✅ Works — you're modifying the array, not reassigning nums
nums = [5, 6];        // ❌ Fails
```

> **Mental model**: `const` locks the *box* (the variable), not the *contents* of the box.

**Rule of thumb**: Use `const` by default. Switch to `let` only when you know you'll reassign.

---

### 1.3 `var` — The Old, Broken Way (Understand It, Avoid It)

`var` is function-scoped, NOT block-scoped. This causes bugs that puzzled developers for decades.

```javascript
// C/Java programmer's expectation:
if (true) {
    var x = 10;
}
console.log(x);  // You'd expect an error — but JS prints 10!
// Because var leaks OUT of the if-block into the function scope.

// Compare with let:
if (true) {
    let y = 10;
}
console.log(y);  // ✅ ReferenceError — behaves as you'd expect
```

**The Classic Bug:**
```javascript
for (var i = 0; i < 3; i++) {
    setTimeout(function() {
        console.log(i);  // Prints 3, 3, 3 — NOT 0, 1, 2!
    }, 1000);
}

// With let: works correctly
for (let i = 0; i < 3; i++) {
    setTimeout(function() {
        console.log(i);  // Prints 0, 1, 2 ✅
    }, 1000);
}
```
Why? With `var`, there's only ONE `i` shared across all iterations. With `let`, each iteration gets its own `i`.

---

### 1.4 Hoisting — The Weird Part

JavaScript "hoists" (moves) declarations to the top of their scope before executing code.

```javascript
console.log(x);  // undefined — not an error!
var x = 5;
console.log(x);  // 5

// JavaScript actually sees it as:
var x;           // declaration hoisted to top
console.log(x);  // undefined (declared but not assigned)
x = 5;
console.log(x);  // 5
```

`let` and `const` are also hoisted — but they are **NOT initialized**. Accessing them before declaration throws a `ReferenceError`. The period between the start of the block and the declaration is called the **Temporal Dead Zone (TDZ)**.

```javascript
console.log(y);  // ❌ ReferenceError: Cannot access 'y' before initialization
let y = 5;
```

**Summary**: Always use `let` and `const`. Forget `var` exists.

---

## 2. Dynamic Typing & Type Coercion

### 2.1 Dynamic Typing

In C/Java/C++, types are fixed at compile time:
```java
int x = 5;
x = "hello";  // Compile error in Java
```

In JavaScript, a variable can hold ANY type, and can change type:
```javascript
let x = 5;
console.log(typeof x);    // "number"

x = "hello";
console.log(typeof x);    // "string"

x = true;
console.log(typeof x);    // "boolean"

x = { name: "Alice" };
console.log(typeof x);    // "object"
```

No errors. JavaScript doesn't care.

---

### 2.2 Type Coercion — JavaScript's Most Notorious Feature

Type coercion means JavaScript **automatically converts** one type to another in operations. This is both powerful and dangerous.

#### String Coercion (+ operator with strings)
```javascript
"5" + 3        // "53"  — number 3 is coerced to string "3"
"5" + true     // "5true"
"5" + null     // "5null"
"5" + undefined // "5undefined"
```
The `+` operator, when one operand is a string, **concatenates** instead of adding.

#### Number Coercion (arithmetic operators: -, *, /, %)
```javascript
"5" - 3        // 2    — string "5" is coerced to number
"5" * 2        // 10
"5" / "2"      // 2.5
true + 1       // 2    — true becomes 1
false + 1      // 1    — false becomes 0
null + 1       // 1    — null becomes 0
undefined + 1  // NaN  — undefined becomes NaN
"abc" - 1      // NaN  — "abc" can't become a number
```

#### The Famous Weird Examples
```javascript
[] + []        // ""    (two arrays coerced to empty strings)
[] + {}        // "[object Object]"
{} + []        // 0     (depends on context — {} is treated as block, not object)
"" + 0         // "0"
0 + ""         // "0"
```

Don't memorize the weird ones — just understand WHY they happen (JS tries to convert types). The important ones are the first group.

#### Explicit Conversion (Recommended Approach)
Instead of relying on coercion, convert explicitly:

```javascript
// To Number:
Number("42")      // 42
Number("abc")     // NaN
Number(true)      // 1
Number(false)     // 0
Number(null)      // 0
Number(undefined) // NaN
parseInt("42px")  // 42   — grabs the leading number
parseFloat("3.14abc") // 3.14

// To String:
String(42)        // "42"
String(true)      // "true"
String(null)      // "null"
(42).toString()   // "42"

// To Boolean:
Boolean(0)        // false
Boolean("")       // false
Boolean(null)     // false
Boolean("hello")  // true
Boolean(1)        // true
```

---

## 3. `==` vs `===`

This is crucial. Always understand both, but use `===` in your code.

### `===` — Strict Equality (Recommended)
Compares **value AND type**. No coercion. Behaves like `==` in C/Java.

```javascript
5 === 5          // true
5 === "5"        // false  — different types
null === null    // true
null === undefined // false
```

### `==` — Loose Equality (Avoid)
Compares **value only**, performing type coercion first.

```javascript
5 == "5"         // true   — "5" coerced to 5
0 == false       // true   — false coerced to 0
0 == ""          // true   — "" coerced to 0
null == undefined // true  — special rule
null == 0        // false  — special rule (null only == undefined)
[] == false      // true   — [] becomes "", "" becomes 0, false becomes 0
```

### The Coercion Rules for `==` (simplified):
1. If types are same → compare directly (same as `===`)
2. `null == undefined` → always `true` (and nothing else)
3. number vs string → convert string to number, then compare
4. boolean vs anything → convert boolean to number, then compare
5. object vs primitive → convert object to primitive, then compare

**Bottom line**: Use `===` always. Use `==` only when you specifically want `null == undefined` to be true (and even then, there are cleaner ways).

---

## 4. Prototype-Based Inheritance

### The Concept
In Java/C++, inheritance is class-based: classes define blueprints, objects are instances.

In JavaScript, inheritance is **prototype-based**: every object has a hidden link (`[[Prototype]]`) to another object (its prototype). When you access a property, JS looks at the object first, then walks up the prototype chain.

### Simple Analogy
Think of it like a chain of lookup tables:
```
myObject → prototypeObject → Object.prototype → null
```
If JS doesn't find a property in `myObject`, it looks in `prototypeObject`, then `Object.prototype`, then gives up.

### Example:
```javascript
const animal = {
    breathe() {
        console.log("Breathing...");
    }
};

const dog = {
    bark() {
        console.log("Woof!");
    }
};

// Set animal as the prototype of dog
Object.setPrototypeOf(dog, animal);

dog.bark();     // "Woof!"   — found directly on dog
dog.breathe();  // "Breathing..." — found on dog's prototype (animal)
```

### How it Works with Constructor Functions (Pre-ES6 style):
```javascript
function Person(name, age) {
    this.name = name;   // instance property
    this.age = age;
}

// Methods go on the prototype (shared by all instances)
Person.prototype.greet = function() {
    console.log("Hi, I'm " + this.name);
};

const alice = new Person("Alice", 30);
const bob   = new Person("Bob", 25);

alice.greet();  // "Hi, I'm Alice"
bob.greet();    // "Hi, I'm Bob"

// Both share the SAME greet function via prototype
// Rather than each having their own copy (memory efficient)
alice.greet === bob.greet  // true — same function reference
```

### ES6 Classes — Syntactic Sugar Over Prototypes:
```javascript
class Person {
    constructor(name, age) {
        this.name = name;
        this.age = age;
    }

    greet() {
        console.log(`Hi, I'm ${this.name}`);
    }
}

class Employee extends Person {
    constructor(name, age, company) {
        super(name, age);        // calls Person's constructor
        this.company = company;
    }

    introduce() {
        console.log(`I work at ${this.company}`);
    }
}

const emp = new Employee("Alice", 30, "Google");
emp.greet();       // "Hi, I'm Alice"    — inherited from Person
emp.introduce();   // "I work at Google" — own method
```

This looks like Java — but under the hood, it's still prototypes. The `class` keyword is just cleaner syntax.

### Checking the Prototype Chain:
```javascript
console.log(emp instanceof Employee); // true
console.log(emp instanceof Person);   // true  — because of prototype chain
console.log(emp instanceof Object);   // true  — everything inherits from Object
```

---

## 5. Functions as First-Class Citizens

In C, functions exist but you pass them around via pointers. In Java, you'd use interfaces/lambdas. In JavaScript, **functions are just values** — you can store, pass, and return them like any number or string.

### 5.1 Storing Functions in Variables:
```javascript
const greet = function(name) {
    return "Hello, " + name;
};

console.log(greet("Alice"));  // "Hello, Alice"
```

### 5.2 Passing Functions as Arguments (Callbacks):
```javascript
function doTwice(fn) {
    fn();
    fn();
}

function sayHi() {
    console.log("Hi!");
}

doTwice(sayHi);   // prints "Hi!" twice
doTwice(function() { console.log("Hello!"); });  // anonymous function
```

This is the foundation of callbacks — used EVERYWHERE in JavaScript.

### 5.3 Returning Functions from Functions:
```javascript
function multiplier(factor) {
    return function(number) {
        return number * factor;
    };
}

const double = multiplier(2);
const triple = multiplier(3);

console.log(double(5));  // 10
console.log(triple(5));  // 15
```

Here, `multiplier` returns a NEW function each time. The returned function "remembers" `factor` — this is a **closure** (covered in Phase 2).

### 5.4 Arrow Functions (ES6):
```javascript
// Traditional function
const add = function(a, b) { return a + b; };

// Arrow function — shorter syntax
const add = (a, b) => a + b;

// Single parameter — no parentheses needed
const square = x => x * x;

// No parameters
const greet = () => "Hello!";

// Multi-line arrow function
const add = (a, b) => {
    const result = a + b;
    return result;   // explicit return needed with curly braces
};
```

**Important difference**: Arrow functions do NOT have their own `this`. They inherit `this` from their surrounding scope. (This becomes very important in Phase 2.)

### 5.5 Higher-Order Functions (HOFs):
Functions that take or return other functions. This is functional programming — very common in JS.

```javascript
const numbers = [1, 2, 3, 4, 5];

// map — transforms each element, returns new array
const doubled = numbers.map(n => n * 2);
// [2, 4, 6, 8, 10]

// filter — keeps elements where condition is true
const evens = numbers.filter(n => n % 2 === 0);
// [2, 4]

// reduce — accumulates to a single value
const sum = numbers.reduce((accumulator, n) => accumulator + n, 0);
// 15

// Chaining them together:
const result = [1, 2, 3, 4, 5]
    .filter(n => n % 2 !== 0)   // [1, 3, 5]
    .map(n => n * n)             // [1, 9, 25]
    .reduce((acc, n) => acc + n, 0); // 35
```

---

## 6. `null` vs `undefined` vs `NaN`

This confuses everyone coming from other languages. JavaScript has TWO "nothing" values.

### `undefined` — Declared but not assigned
```javascript
let x;
console.log(x);           // undefined — variable exists, has no value

function greet(name) {
    console.log(name);    // undefined — if called without argument
}
greet();

const obj = { a: 1 };
console.log(obj.b);       // undefined — property doesn't exist

function noReturn() { }
console.log(noReturn());  // undefined — no return statement
```

`undefined` means: **"this thing exists, but no value was ever given to it"**

### `null` — Intentionally empty
```javascript
let user = null;  // Intentionally set to "nothing"
```

`null` means: **"this thing exists, and I'm explicitly saying it has no value"**

### The Difference in Practice:
```javascript
let a;           // undefined — forgot to assign, or not yet assigned
let b = null;    // null — deliberately empty, like "no user logged in"

typeof undefined  // "undefined"
typeof null       // "object"  ← famous JavaScript bug (kept for legacy reasons)

undefined == null  // true  (loose equality — both are "empty")
undefined === null // false (strict equality — different types)
```

**Rule**: Use `null` when YOU want to set something to empty. `undefined` is what JS sets automatically.

### `NaN` — Not a Number
`NaN` is a numeric value that represents an invalid arithmetic result.

```javascript
"abc" * 2       // NaN
0 / 0           // NaN
Math.sqrt(-1)   // NaN
parseInt("xyz") // NaN
Number("hello") // NaN

typeof NaN      // "number" ← yes, NaN is of type number (confusing but true)
```

**The weird part**: `NaN` is not equal to itself!
```javascript
NaN === NaN     // false!
NaN == NaN      // false!

// Use isNaN() or Number.isNaN() to check:
isNaN(NaN)            // true
isNaN("abc")          // true  (converts to NaN first, then checks)
Number.isNaN(NaN)     // true
Number.isNaN("abc")   // false (stricter — only true if value IS NaN, not just NaN-like)
```

**Summary Table:**

| Value | Type | Meaning |
|---|---|---|
| `undefined` | `"undefined"` | Not assigned / doesn't exist |
| `null` | `"object"` | Intentionally empty |
| `NaN` | `"number"` | Invalid arithmetic result |

---

## 7. Truthy & Falsy Values

In C/Java, only booleans (or 0/1) are used in conditions. In JavaScript, **any value** can be used in a boolean context, and it's treated as either truthy or falsy.

### The 6 Falsy Values (Memorize These)
```javascript
false
0            // zero
-0           // negative zero
""           // empty string ('' or ``)
null
undefined
NaN
```

**Everything else is truthy.** That includes:
```javascript
true
1, -1, 0.5   // any non-zero number
"0"          // non-empty string (even "false" or "0")
[]           // empty array
{}           // empty object
function(){} // functions
```

### In Practice:
```javascript
if ("") {
    console.log("truthy");
} else {
    console.log("falsy");  // This runs — empty string is falsy
}

if ("hello") {
    console.log("truthy");  // This runs — non-empty string is truthy
}

if (0) {
    console.log("truthy");
} else {
    console.log("falsy");  // This runs
}

if ([]) {
    console.log("truthy");  // This runs! Empty array is truthy
}
```

### Practical Uses:
```javascript
// Checking if variable has a value:
let name = getUserInput();
if (name) {                        // falsy if null, undefined, or ""
    console.log("Hello, " + name);
}

// Default values with ||
function greet(name) {
    name = name || "Guest";        // if name is falsy, use "Guest"
    console.log("Hello, " + name);
}

// Modern way — Nullish Coalescing ??
function greet(name) {
    name = name ?? "Guest";        // only if name is null or undefined (not just falsy)
}

greet("Alice");   // "Hello, Alice"
greet("");        // "Hello, " with ||, "Hello, " with ?? (empty string is kept)
greet();          // "Hello, Guest"
```

---

## 8. Data Types

JavaScript has **8 data types**: 7 primitives + 1 object type.

### Primitives (immutable, stored by value):
```javascript
// 1. Number — all numbers (integers AND floats are the same type)
let age = 25;
let pi  = 3.14;
let big = 1e6;          // 1000000
let inf = Infinity;
let neg = -Infinity;

// Integer limits — JS numbers are 64-bit floating point (IEEE 754)
// Safe integer range: -(2^53 - 1) to (2^53 - 1)
Number.MAX_SAFE_INTEGER  // 9007199254740991
Number.MIN_SAFE_INTEGER  // -9007199254740991

// Floating point gotcha (like in all IEEE 754 languages):
0.1 + 0.2   // 0.30000000000000004 — NOT 0.3!
// Fix: Math.round((0.1 + 0.2) * 100) / 100  → 0.3


// 2. BigInt — for integers beyond safe integer range
let hugeNum = 9007199254740992n;  // notice the 'n' suffix
let bigCalc = 100n + 200n;        // 300n


// 3. String — text, enclosed in '', "", or ``
let name    = "Alice";
let city    = 'Paris';
let message = `Hello, ${name}`;   // template literal (covered later)

// Strings are immutable:
let str = "hello";
str[0] = "H";           // silently fails — str is still "hello"
let newStr = "H" + str.slice(1);  // "Hello" — create a new string


// 4. Boolean
let isActive = true;
let isLogged = false;


// 5. undefined
let x;  // undefined


// 6. null
let user = null;


// 7. Symbol — unique identifier (advanced, rarely needed at first)
const id1 = Symbol("id");
const id2 = Symbol("id");
id1 === id2;  // false — every Symbol is unique


// 8. Object (everything else — NOT a primitive)
let obj   = { name: "Alice" };
let arr   = [1, 2, 3];
let fn    = function() {};
let date  = new Date();
```

### Primitives vs Objects — Key Difference:
```javascript
// Primitives are copied by VALUE:
let a = 5;
let b = a;
b = 10;
console.log(a);  // 5 — unchanged

// Objects are copied by REFERENCE:
let obj1 = { x: 5 };
let obj2 = obj1;      // obj2 points to the SAME object
obj2.x = 10;
console.log(obj1.x);  // 10 — changed! Because obj1 and obj2 point to same object
```

---

## 9. Operators

Coming from C/Java, most operators are identical. Here are the JS-specific ones and the gotchas.

### Arithmetic:
```javascript
5 + 3    // 8
5 - 3    // 2
5 * 3    // 15
5 / 3    // 1.6666... (no integer division! JS always returns float)
5 % 3    // 2  (modulo)
5 ** 3   // 125 (exponentiation — same as Math.pow(5, 3))
```

**Note**: No integer division in JS. `10 / 3` is `3.333...`, not `3`. Use `Math.floor(10 / 3)` if you want `3`.

### Comparison:
```javascript
>   >=   <   <=   // same as C/Java
==  ===  !=  !==  // loose vs strict (always use === and !==)
```

### Logical:
```javascript
&&  // AND
||  // OR
!   // NOT
```

**Short-circuit evaluation** (same as C/Java, but with an extra use):
```javascript
// && returns the first falsy value, or the last value
true && "hello"   // "hello"
false && "hello"  // false
null && "hello"   // null

// || returns the first truthy value, or the last value
false || "hello"  // "hello"
"world" || "hello" // "world"

// Practical use:
const name = user && user.name;     // safe access — if user is falsy, skip
const display = name || "Anonymous"; // default value
```

### Nullish Coalescing `??` (ES2020):
```javascript
// Like ||, but only triggers on null or undefined (not 0, "", false)
null ?? "default"       // "default"
undefined ?? "default"  // "default"
0 ?? "default"          // 0     ← different from ||
"" ?? "default"         // ""    ← different from ||
false ?? "default"      // false ← different from ||
```

### Optional Chaining `?.` (ES2020):
```javascript
const user = null;
console.log(user.name);    // ❌ TypeError: Cannot read property 'name' of null
console.log(user?.name);   // ✅ undefined — safely returns undefined

// Works with methods too:
user?.greet();             // undefined — doesn't throw error
arr?.map(x => x * 2);     // safe array method call

// Chaining:
user?.address?.city?.zipCode  // each step is safe
```

### Ternary:
```javascript
// Same as C/Java
let status = age >= 18 ? "adult" : "minor";
```

### Assignment Operators:
```javascript
x += 5   // x = x + 5
x -= 5
x *= 5
x /= 5
x **= 2  // x = x ** 2
x ??= 0  // x = x ?? 0  (assign only if x is null/undefined)
x ||= 0  // x = x || 0  (assign only if x is falsy)
x &&= 5  // x = x && 5  (assign only if x is truthy)
```

---

## 10. Control Flow

Mostly identical to C/Java. Here are the differences and additions.

### if / else if / else:
```javascript
if (score >= 90) {
    console.log("A");
} else if (score >= 80) {
    console.log("B");
} else {
    console.log("F");
}
```

### switch:
```javascript
switch (day) {
    case "Monday":
        console.log("Start of week");
        break;
    case "Friday":
        console.log("End of week");
        break;
    default:
        console.log("Midweek");
}
```

### for loop:
```javascript
// Classic C-style
for (let i = 0; i < 5; i++) {
    console.log(i);
}

// for...of — iterate over VALUES of an iterable (arrays, strings, etc.)
const fruits = ["apple", "banana", "mango"];
for (const fruit of fruits) {
    console.log(fruit);  // apple, banana, mango
}

// for...in — iterate over KEYS of an object
const person = { name: "Alice", age: 30 };
for (const key in person) {
    console.log(key, person[key]);  // name Alice, age 30
}
// ⚠️ Avoid for...in on arrays — use for...of instead
```

### while / do...while:
```javascript
let i = 0;
while (i < 5) {
    console.log(i);
    i++;
}

let j = 0;
do {
    console.log(j);
    j++;
} while (j < 5);
```

### try / catch / finally:
```javascript
try {
    let result = riskyOperation();
} catch (error) {
    console.log("Error:", error.message);
} finally {
    console.log("Always runs");
}

// Throwing errors:
function divide(a, b) {
    if (b === 0) {
        throw new Error("Division by zero");  // throws Error object
    }
    return a / b;
}
```

---

## 11. Arrays

Arrays in JS are dynamic, can hold mixed types, and have tons of built-in methods.

### Creating Arrays:
```javascript
const fruits  = ["apple", "banana", "mango"];  // preferred
const mixed   = [1, "hello", true, null, {a: 1}];  // mixed types allowed
const empty   = [];
const sized   = new Array(5);   // [empty × 5] — avoid this syntax
```

### Accessing & Modifying:
```javascript
const arr = [10, 20, 30, 40, 50];

arr[0]           // 10
arr[arr.length - 1]  // 50 (last element — no arr[-1] in JS!)
arr[-1]          // undefined — negative indexing doesn't work!

arr[0] = 99;     // modifies in place
arr.length       // 5
```

### Essential Array Methods:
```javascript
const arr = [1, 2, 3, 4, 5];

// Add / Remove
arr.push(6);          // add to end → [1,2,3,4,5,6]
arr.pop();            // remove from end → [1,2,3,4,5]
arr.unshift(0);       // add to front → [0,1,2,3,4,5]
arr.shift();          // remove from front → [1,2,3,4,5]

// Search
arr.indexOf(3);       // 2 — index of value 3
arr.includes(3);      // true
arr.find(x => x > 3);   // 4 — first element matching condition
arr.findIndex(x => x > 3);  // 3 — index of first match

// Slice & Splice
arr.slice(1, 3);      // [2, 3] — non-destructive, returns new array
arr.splice(1, 2);     // removes 2 elements at index 1 — mutates original!
arr.splice(1, 0, 99); // inserts 99 at index 1

// Transform
arr.map(x => x * 2);       // [2,4,6,8,10] — new array
arr.filter(x => x > 2);    // [3,4,5] — new array
arr.reduce((acc, x) => acc + x, 0);  // 15 — single value

// Sort
arr.sort();                      // sorts in place (alphabetical by default!)
arr.sort((a, b) => a - b);      // numeric ascending
arr.sort((a, b) => b - a);      // numeric descending

// Other
arr.join(", ");        // "1, 2, 3, 4, 5" — to string
arr.reverse();         // reverses in place
arr.flat();            // flattens nested arrays one level
arr.flatMap(x => [x, x * 2]);   // map + flatten
arr.every(x => x > 0);  // true — all elements satisfy condition
arr.some(x => x > 4);   // true — at least one satisfies condition

// Combine arrays
const a = [1, 2];
const b = [3, 4];
a.concat(b);           // [1, 2, 3, 4]
[...a, ...b];          // [1, 2, 3, 4] — spread operator (same result)
```

---

## 12. Objects

Objects are JavaScript's most fundamental data structure — like a combination of a hash map and a struct.

### Creating Objects:
```javascript
// Object literal (most common)
const person = {
    name: "Alice",
    age: 30,
    isActive: true,
    address: {            // nested object
        city: "London",
        zip: "E1 6AN"
    },
    greet() {             // method shorthand
        console.log("Hi, I'm " + this.name);
    }
};
```

### Accessing Properties:
```javascript
// Dot notation (preferred when key is known)
person.name           // "Alice"
person.address.city   // "London"

// Bracket notation (use when key is dynamic)
const key = "name";
person[key]           // "Alice"
person["age"]         // 30

// Non-existent property:
person.phone          // undefined (not an error)
```

### Modifying Objects:
```javascript
person.age = 31;           // update
person.email = "a@b.com";  // add new property
delete person.isActive;    // remove property
```

### Checking Properties:
```javascript
"name" in person           // true — checks own + prototype
person.hasOwnProperty("name")  // true — checks own properties only
Object.keys(person)        // ["name", "age", "address", "greet"]
Object.values(person)      // ["Alice", 30, {...}, function]
Object.entries(person)     // [["name","Alice"], ["age",30], ...]
```

### Object Methods:
```javascript
// Merge objects
const defaults = { theme: "light", lang: "en" };
const user = { lang: "fr", name: "Alice" };

const config = Object.assign({}, defaults, user);
// { theme: "light", lang: "fr", name: "Alice" }

// Spread (cleaner way):
const config = { ...defaults, ...user };
// same result — later properties override earlier ones

// Copy an object (shallow):
const copy = { ...original };

// Freeze an object (make immutable):
const frozen = Object.freeze({ x: 1 });
frozen.x = 99;   // silently fails
```

### Shorthand Property Names (ES6):
```javascript
const name = "Alice";
const age  = 30;

// Old way:
const person = { name: name, age: age };

// Shorthand (when variable name matches key):
const person = { name, age };   // same thing
```

---

## 13. Template Literals

Template literals replace string concatenation. They use backtick `` ` `` instead of quotes.

### Basic Usage:
```javascript
const name = "Alice";
const age  = 30;

// Old way:
const msg = "Hello, " + name + "! You are " + age + " years old.";

// Template literal:
const msg = `Hello, ${name}! You are ${age} years old.`;
```

### Expressions Inside `${}`:
```javascript
const a = 5, b = 3;
console.log(`Sum: ${a + b}`);          // "Sum: 8"
console.log(`Max: ${Math.max(a, b)}`); // "Max: 5"
console.log(`${a > b ? "a" : "b"} is bigger`); // "a is bigger"

// Function calls:
const user = { name: "alice" };
console.log(`Hello, ${user.name.toUpperCase()}`); // "Hello, ALICE"
```

### Multi-line Strings:
```javascript
// Old way (ugly):
const html = "<div>\n  <p>Hello</p>\n</div>";

// Template literal (preserves actual line breaks):
const html = `
<div>
  <p>Hello</p>
</div>
`;
```

---

## 14. Destructuring

Destructuring lets you unpack values from arrays or properties from objects into individual variables.

### Array Destructuring:
```javascript
const coords = [10, 20, 30];

// Old way:
const x = coords[0];
const y = coords[1];
const z = coords[2];

// Destructuring:
const [x, y, z] = coords;  // x=10, y=20, z=30

// Skip elements:
const [, second, , fourth] = [1, 2, 3, 4];  // second=2, fourth=4

// Default values:
const [a = 0, b = 0, c = 0] = [1, 2];  // a=1, b=2, c=0 (default)

// Swap variables:
let m = 1, n = 2;
[m, n] = [n, m];   // m=2, n=1

// Rest:
const [first, ...rest] = [1, 2, 3, 4, 5];
// first=1, rest=[2,3,4,5]
```

### Object Destructuring:
```javascript
const person = { name: "Alice", age: 30, city: "London" };

// Old way:
const name = person.name;
const age  = person.age;

// Destructuring:
const { name, age } = person;  // variable names must match keys

// Rename while destructuring:
const { name: personName, age: personAge } = person;
// personName="Alice", personAge=30

// Default values:
const { name, country = "UK" } = person;  // country="UK" (not in person)

// Nested destructuring:
const user = {
    id: 1,
    address: { city: "London", zip: "E1" }
};
const { address: { city, zip } } = user;  // city="London", zip="E1"

// Rest:
const { name: n, ...rest } = person;
// n="Alice", rest={ age: 30, city: "London" }
```

### Destructuring in Function Parameters:
```javascript
// Instead of:
function greet(person) {
    console.log("Hello, " + person.name + "! Age: " + person.age);
}

// Destructure directly in params:
function greet({ name, age }) {
    console.log(`Hello, ${name}! Age: ${age}`);
}

greet({ name: "Alice", age: 30 });  // "Hello, Alice! Age: 30"
```

---

## 15. Spread & Rest Operators

Both use `...` syntax — context determines which one it is.

### Spread Operator — "spread out" a collection:
```javascript
// Spreading an array:
const arr1 = [1, 2, 3];
const arr2 = [4, 5, 6];
const combined = [...arr1, ...arr2];      // [1, 2, 3, 4, 5, 6]
const withExtra = [0, ...arr1, 4];        // [0, 1, 2, 3, 4]

// Copy array (shallow):
const copy = [...arr1];

// Pass array as function arguments:
Math.max(...arr1);   // same as Math.max(1, 2, 3) → 3

// Spreading an object:
const defaults = { theme: "dark", lang: "en" };
const overrides = { lang: "fr" };
const merged = { ...defaults, ...overrides };  // { theme: "dark", lang: "fr" }

// Copy object:
const objCopy = { ...original };

// Add properties while copying:
const updated = { ...person, age: 31 };  // all of person, but with age=31
```

### Rest Operator — "collect the rest" into a collection:
```javascript
// In function parameters:
function sum(...numbers) {
    // numbers is an array of all arguments
    return numbers.reduce((acc, n) => acc + n, 0);
}
sum(1, 2, 3, 4, 5);   // 15

// Mixed:
function first(a, b, ...others) {
    console.log(a);       // 1
    console.log(b);       // 2
    console.log(others);  // [3, 4, 5]
}
first(1, 2, 3, 4, 5);

// In destructuring (already seen above):
const [head, ...tail] = [1, 2, 3, 4];    // head=1, tail=[2,3,4]
const { x, ...remaining } = { x: 1, y: 2, z: 3 }; // x=1, remaining={y:2,z:3}
```

### Spread vs Rest — How to Tell Them Apart:
```javascript
// REST — collects multiple values INTO one variable (on the left side / in params)
const [a, ...rest] = [1, 2, 3];   // rest = [2, 3]
function fn(...args) {}            // args collects all arguments

// SPREAD — expands one variable INTO multiple values (on the right side / in calls)
const arr = [...existing, 4, 5];  // spreads existing
Math.max(...arr);                  // spreads arr into individual args
```

---

## 16. `typeof` & `instanceof`

### `typeof` — Check the type of a primitive:
```javascript
typeof 42            // "number"
typeof 3.14          // "number"
typeof "hello"       // "string"
typeof true          // "boolean"
typeof undefined     // "undefined"
typeof null          // "object" ← famous bug (avoid using typeof for null check)
typeof {}            // "object"
typeof []            // "object" ← arrays are objects!
typeof function(){}  // "function"
typeof Symbol()      // "symbol"
typeof 42n           // "bigint"

// Practical use:
function process(value) {
    if (typeof value === "string") {
        return value.toUpperCase();
    } else if (typeof value === "number") {
        return value * 2;
    }
}
```

**Checking for null** (since `typeof null === "object"`):
```javascript
// Wrong way:
typeof value === "object"  // true for null, arrays, objects — too broad

// Right way to check null:
value === null

// Check for object (not null, not array):
value !== null && typeof value === "object" && !Array.isArray(value)

// Check for array:
Array.isArray(value)   // the cleanest way
```

### `instanceof` — Check if object was created from a class/constructor:
```javascript
const arr = [1, 2, 3];
arr instanceof Array      // true
arr instanceof Object     // true (everything inherits from Object)

const today = new Date();
today instanceof Date     // true
today instanceof Object   // true

class Animal {}
class Dog extends Animal {}

const d = new Dog();
d instanceof Dog      // true
d instanceof Animal   // true  — inheritance chain
d instanceof Object   // true

// Primitives:
42 instanceof Number  // false (it's a primitive, not an object)
```

### `typeof` vs `instanceof` — When to Use Which:
```javascript
// Use typeof for: primitives (string, number, boolean, undefined, function)
typeof "hello" === "string"    // ✅

// Use instanceof for: objects, arrays, class instances, custom types
[] instanceof Array             // ✅
user instanceof User            // ✅

// Null check — use ===:
value === null                  // ✅

// Array check — use Array.isArray():
Array.isArray([])               // ✅ (most reliable)
```

---

## Quick Reference Card

```
VARIABLE DECLARATIONS:
  const  → can't reassign, block-scoped (default choice)
  let    → can reassign, block-scoped
  var    → avoid it

TYPE COERCION SHORTCUTS:
  +"42"       → 42      (unary + converts to number)
  42 + ""     → "42"   (concatenation converts to string)
  !!value     → boolean (double negation converts to boolean)

EQUALITY:
  ===  strict (always use this)
  ==   loose (avoid)

NOTHING VALUES:
  undefined  → JS-assigned empty
  null       → intentionally empty
  NaN        → bad math result (check with Number.isNaN())

TRUTHY/FALSY — 6 FALSY VALUES:
  false, 0, -0, "", null, undefined, NaN

KEY ARRAY METHODS:
  push/pop (end), unshift/shift (front)
  map, filter, reduce
  find, findIndex, includes, indexOf
  slice (non-mutating), splice (mutating)

KEY OBJECT METHODS:
  Object.keys(), Object.values(), Object.entries()
  Object.assign(), Object.freeze()
  { ...spread }

OPERATORS:
  ??   nullish coalescing (null/undefined only)
  ?.   optional chaining (safe property access)
  **   exponentiation (5 ** 2 = 25)
```

---

*You now have a complete foundation for JavaScript Phase 1. The next phase dives into the Event Loop, Closures, and async programming — the parts that make JavaScript truly unique.*
