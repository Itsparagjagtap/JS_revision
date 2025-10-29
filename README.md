

## Fundamentals & Basics

### 1. Variables: var, let, const
**Explanation**: Different ways to declare variables with different scoping rules.

```javascript
// var: function-scoped, hoisted, can be redeclared
var x = 5;
var x = 10; // Allowed

// let: block-scoped, hoisted but in TDZ, cannot be redeclared
let y = 5;
// let y = 10; // SyntaxError

// const: block-scoped, must be initialized, cannot be reassigned
const z = 5;
// z = 10; // TypeError

// Scope differences
function test() {
    if (true) {
        var a = 'var'; // Function-scoped
        let b = 'let'; // Block-scoped
        const c = 'const'; // Block-scoped
    }
    console.log(a); // "var" (accessible)
    // console.log(b); // ReferenceError
    // console.log(c); // ReferenceError
}
```

**Key Points**:
- `var`: Function-scoped, hoisted, can be redeclared
- `let`: Block-scoped, hoisted but in Temporal Dead Zone, cannot be redeclared
- `const`: Block-scoped, must be initialized, cannot be reassigned (but objects/arrays can be mutated)

### 2. Data Types
**Explanation**: JavaScript has primitive and reference types.

```javascript
// Primitive types (immutable)
let str = 'hello';        // String
let num = 42;             // Number
let bool = true;          // Boolean
let nul = null;           // Null
let undef = undefined;    // Undefined
let sym = Symbol('id');   // Symbol
let big = 123n;           // BigInt

// Reference types (mutable)
let obj = {};             // Object
let arr = [];             // Array (type of object)
let func = function() {}; // Function (type of object)
```

**Key Points**:
- Primitive types are stored by value
- Reference types are stored by reference
- `typeof null` returns `"object"` (historical bug)
- Arrays and functions are objects

### 3. Type Coercion
**Explanation**: JavaScript automatically converts values between types in certain contexts.

```javascript
// Implicit coercion
console.log('5' + 3);        // "53" (string concatenation)
console.log('5' - 3);        // 2 (number subtraction)
console.log('5' * '2');      // 10 (number multiplication)
console.log(true + 1);        // 2 (boolean to number)
console.log([] + []);        // "" (empty string)
console.log([] + {});        // "[object Object]"

// Explicit coercion
console.log(Number('5'));    // 5
console.log(String(5));       // "5"
console.log(Boolean(0));     // false
```

**Key Points**:
- `+` operator prefers string concatenation
- `-`, `*`, `/` prefer numeric operations
- Empty arrays and objects convert to strings
- `null` and `undefined` behave differently in coercion

### 4. Strict Mode
**Explanation**: Strict mode makes JavaScript execute in a stricter way, catching common errors and preventing unsafe actions.

```javascript
'use strict';

// Prevents accidental global variables
function test() {
    x = 3.14; // Throws ReferenceError in strict mode
}

// Prevents duplicate parameter names
function duplicate(a, a) { // SyntaxError in strict mode
    return a + a;
}

// this is undefined in function calls
function myFunction() {
    console.log(this); // undefined in strict mode
}
```

**Key Points**:
- Prevents accidental creation of global variables
- Disallows duplicate parameter names
- Makes `this` undefined in function calls (not window)
- Prevents deleting properties, functions, or variables
- Throws errors for deprecated features

---

## Loops & Control Flow

### 1. For Loop
**Explanation**: Repeats a block of code a specified number of times.

```javascript
// Traditional for loop
for (let i = 0; i < 5; i++) {
    console.log(i); // 0, 1, 2, 3, 4
}

// For loop with array
const fruits = ['apple', 'banana', 'orange'];
for (let i = 0; i < fruits.length; i++) {
    console.log(fruits[i]);
}
```

### 2. While Loop
**Explanation**: Repeats a block of code while a condition is true.

```javascript
let i = 0;
while (i < 5) {
    console.log(i); // 0, 1, 2, 3, 4
    i++;
}

// Infinite loop prevention
let count = 0;
while (true) {
    count++;
    if (count > 10) break; // Exit loop
}
```

### 3. Do-While Loop
**Explanation**: Executes code block once, then repeats while condition is true.

```javascript
let i = 0;
do {
    console.log(i); // 0, 1, 2, 3, 4
    i++;
} while (i < 5);

// Guaranteed to run at least once
let x = 10;
do {
    console.log(x); // 10 (runs even though condition is false)
} while (x < 5);
```

### 4. For...In Loop
**Explanation**: Iterates over enumerable properties of an object.

```javascript
const person = { name: 'John', age: 30, city: 'NYC' };

for (let key in person) {
    console.log(key, person[key]);
    // name John
    // age 30
    // city NYC
}

// With arrays (not recommended, use for...of)
const arr = [1, 2, 3];
for (let index in arr) {
    console.log(index, arr[index]); // 0 1, 1 2, 2 3
}
```

### 5. For...Of Loop
**Explanation**: Iterates over iterable objects (arrays, strings, etc.).

```javascript
// With arrays
const fruits = ['apple', 'banana', 'orange'];
for (let fruit of fruits) {
    console.log(fruit); // apple, banana, orange
}

// With strings
const str = 'hello';
for (let char of str) {
    console.log(char); // h, e, l, l, o
}

// With Set
const set = new Set([1, 2, 3]);
for (let value of set) {
    console.log(value); // 1, 2, 3
}
```

### 6. If-Else Statement
**Explanation**: Executes code based on conditions.

```javascript
const age = 18;

if (age >= 18) {
    console.log('Adult');
} else {
    console.log('Minor');
}

// Multiple conditions
if (age < 13) {
    console.log('Child');
} else if (age < 18) {
    console.log('Teenager');
} else {
    console.log('Adult');
}
```

### 7. Ternary Operator
**Explanation**: Shorthand for if-else statement.

```javascript
const age = 18;
const status = age >= 18 ? 'Adult' : 'Minor';
console.log(status); // "Adult"

// Nested ternary
const grade = score >= 90 ? 'A' : score >= 80 ? 'B' : 'C';
```

### 8. Switch Statement
**Explanation**: Evaluates an expression and executes code based on matching case.

```javascript
const day = 'Monday';

switch (day) {
    case 'Monday':
        console.log('Start of week');
        break;
    case 'Friday':
        console.log('End of week');
        break;
    default:
        console.log('Mid week');
}

// Without break (falls through)
const num = 1;
switch (num) {
    case 1:
    case 2:
        console.log('Small number'); // Executes for both 1 and 2
        break;
    case 3:
        console.log('Large number');
        break;
}
```

### 9. Break Statement
**Explanation**: Terminates the current loop or switch statement.

```javascript
for (let i = 0; i < 10; i++) {
    if (i === 5) break; // Exit loop when i is 5
    console.log(i); // 0, 1, 2, 3, 4
}
```

### 10. Continue Statement
**Explanation**: Skips the current iteration and continues with the next iteration.

```javascript
for (let i = 0; i < 10; i++) {
    if (i === 5) continue; // Skip when i is 5
    console.log(i); // 0, 1, 2, 3, 4, 6, 7, 8, 9
}
```

### 11. Labeled Statements
**Explanation**: Labels can be used with break and continue to control nested loops.

```javascript
outerLoop: for (let i = 0; i < 3; i++) {
    innerLoop: for (let j = 0; j < 3; j++) {
        if (i === 1 && j === 1) {
            break outerLoop; // Breaks outer loop
        }
        console.log(i, j);
    }
}
```

**Key Points**:
- `for` loop: Best for known number of iterations
- `while` loop: Best when condition needs to be checked first
- `do-while`: Executes at least once
- `for...in`: Iterates over object properties
- `for...of`: Iterates over iterable values
- `break`: Exits loop/switch
- `continue`: Skips to next iteration

---

## Functions & Scope

### 1. Function Declarations vs Expressions
**Explanation**: Different ways to define functions with different hoisting behavior.

```javascript
// Function Declaration (hoisted)
sayHello(); // Works! Function is hoisted
function sayHello() {
    console.log('Hello!');
}

// Function Expression (not hoisted)
// sayHi(); // Error! Cannot access before initialization
const sayHi = function() {
    console.log('Hi!');
};

// Named Function Expression
const factorial = function fact(n) {
    if (n <= 1) return 1;
    return n * fact(n - 1); // Can reference itself by name
};
```

**Key Points**:
- Function declarations are fully hoisted
- Function expressions are not hoisted (behave like variables)
- Named function expressions can reference themselves

### 2. Function Parameters & Arguments
**Explanation**: How functions receive and handle input values.

```javascript
// Parameters vs Arguments
function greet(name, greeting = 'Hello') { // name, greeting are parameters
    console.log(`${greeting}, ${name}!`);
}

greet('John', 'Hi'); // 'John', 'Hi' are arguments
greet('Jane'); // Uses default parameter

// Rest Parameters
function sum(...numbers) {
    return numbers.reduce((acc, num) => acc + num, 0);
}
console.log(sum(1, 2, 3, 4)); // 10

// Arguments object (older way)
function oldWay() {
    console.log(arguments); // Array-like object
    console.log(arguments[0]); // First argument
}
oldWay(1, 2, 3);
```

### 3. Return Statement
**Explanation**: Functions can return values using the return statement.

```javascript
// Explicit return
function add(a, b) {
    return a + b;
}

// Implicit return (arrow functions)
const multiply = (a, b) => a * b;

// Functions without return return undefined
function noReturn() {
    console.log('Hello');
    // Returns undefined
}

// Early return
function checkAge(age) {
    if (age < 0) return 'Invalid age';
    if (age < 18) return 'Minor';
    return 'Adult';
}
```

### 4. Scope (Global, Function, Block)
**Explanation**: Scope determines where variables and functions are accessible.

```javascript
// Global Scope
var globalVar = 'global';
let globalLet = 'global';

function testScope() {
    // Function Scope
    var functionVar = 'function';
    let functionLet = 'function';
    
    if (true) {
        // Block Scope (let, const)
        let blockVar = 'block';
        const blockConst = 'block';
        var blockVarVar = 'block'; // Still function-scoped (hoisted to function)
        
        console.log(blockVar); // "block"
        console.log(blockConst); // "block"
        console.log(functionVar); // "function" (accessible)
    }
    
    console.log(functionVar); // "function"
    console.log(blockVarVar); // "block" (var hoisted to function scope)
    // console.log(blockVar); // ReferenceError (block-scoped)
    // console.log(blockConst); // ReferenceError (block-scoped)
}

// Scope Chain
var outer = 'outer';
function outerFunc() {
    var middle = 'middle';
    
    function innerFunc() {
        var inner = 'inner';
        console.log(inner); // "inner" (local)
        console.log(middle); // "middle" (from outer scope)
        console.log(outer); // "outer" (from global scope)
    }
    
    innerFunc();
}
```

**Key Points**:
- Global scope: Accessible everywhere
- Function scope: Accessible within function (var)
- Block scope: Accessible within block (let, const)
- Scope chain: Inner functions can access outer scope
- Lexical scoping: Scopes are determined at write time, not runtime

### 5. Function Hoisting Basics
**Explanation**: How functions are hoisted compared to variables.

```javascript
// Function declarations are fully hoisted
sayHello(); // Works! Function is available
function sayHello() {
    console.log('Hello!');
}

// Function expressions are NOT hoisted
// sayGoodbye(); // ReferenceError
var sayGoodbye = function() {
    console.log('Goodbye!');
};

// Var hoisting vs Function hoisting
console.log(typeof myFunc); // "function" (function declaration hoisted)
console.log(typeof myVar); // "undefined" (var hoisted but not initialized)

function myFunc() {}
var myVar = function() {};
```

---

## Built-in Methods

### Array Methods

#### Array.prototype.map()
**Purpose**: Creates a new array with the results of calling a function for every array element.

```javascript
const numbers = [1, 2, 3, 4];
const doubled = numbers.map(x => x * 2);
console.log(doubled); // [2, 4, 6, 8]
```

#### Array.prototype.filter()
**Purpose**: Creates a new array with all elements that pass the test implemented by the provided function.

```javascript
const numbers = [1, 2, 3, 4, 5];
const evens = numbers.filter(x => x % 2 === 0);
console.log(evens); // [2, 4]
```

#### Array.prototype.reduce()
**Purpose**: Executes a reducer function on each element, resulting in a single output value.

```javascript
const numbers = [1, 2, 3, 4];
const sum = numbers.reduce((acc, curr) => acc + curr, 0);
console.log(sum); // 10
```

#### Array.prototype.forEach()
**Purpose**: Executes a provided function once for each array element.

```javascript
const fruits = ['apple', 'banana', 'orange'];
fruits.forEach(fruit => console.log(fruit));
// apple, banana, orange
```

#### Array.prototype.find()
**Purpose**: Returns the first element in the array that satisfies the provided testing function.

```javascript
const users = [
    { id: 1, name: 'John' },
    { id: 2, name: 'Jane' }
];
const user = users.find(u => u.id === 2);
console.log(user); // { id: 2, name: 'Jane' }
```

#### Array.prototype.some()
**Purpose**: Tests whether at least one element in the array passes the test implemented by the provided function.

```javascript
const numbers = [1, 2, 3, 4, 5];
const hasEven = numbers.some(x => x % 2 === 0);
console.log(hasEven); // true
```

#### Array.prototype.every()
**Purpose**: Tests whether all elements in the array pass the test implemented by the provided function.

```javascript
const numbers = [2, 4, 6, 8];
const allEven = numbers.every(x => x % 2 === 0);
console.log(allEven); // true
```

#### Array.prototype.includes()
**Purpose**: Determines whether an array includes a certain value among its entries.

```javascript
const fruits = ['apple', 'banana', 'orange'];
console.log(fruits.includes('banana')); // true
```

#### Array.prototype.slice()
**Purpose**: Returns a shallow copy of a portion of an array into a new array object.

```javascript
const numbers = [1, 2, 3, 4, 5];
const sliced = numbers.slice(1, 4);
console.log(sliced); // [2, 3, 4]
```

#### Array.prototype.splice()
**Purpose**: Changes the contents of an array by removing or replacing existing elements and/or adding new elements.

```javascript
const numbers = [1, 2, 3, 4, 5];
numbers.splice(2, 1, 'a', 'b'); // Remove 1 element at index 2, add 'a' and 'b'
console.log(numbers); // [1, 2, 'a', 'b', 4, 5]
```

#### Array.prototype.sort()
**Purpose**: Sorts the elements of an array in place and returns the sorted array.

```javascript
const fruits = ['banana', 'apple', 'orange'];
fruits.sort();
console.log(fruits); // ['apple', 'banana', 'orange']

// With compare function
const numbers = [10, 5, 40, 25, 1000];
numbers.sort((a, b) => a - b); // Ascending order
console.log(numbers); // [5, 10, 25, 40, 1000]
```

#### Array.prototype.reverse()
**Purpose**: Reverses an array in place.

```javascript
const numbers = [1, 2, 3, 4, 5];
numbers.reverse();
console.log(numbers); // [5, 4, 3, 2, 1]
```

#### Array.prototype.join()
**Purpose**: Joins all elements of an array into a string.

```javascript
const fruits = ['apple', 'banana', 'orange'];
console.log(fruits.join(', ')); // "apple, banana, orange"
console.log(fruits.join('-')); // "apple-banana-orange"
```

#### Array.prototype.concat()
**Purpose**: Merges two or more arrays and returns a new array.

```javascript
const arr1 = [1, 2, 3];
const arr2 = [4, 5, 6];
const combined = arr1.concat(arr2);
console.log(combined); // [1, 2, 3, 4, 5, 6]
```

#### Array.prototype.flat()
**Purpose**: Flattens a nested array by a specified depth.

```javascript
const nested = [1, [2, 3], [4, [5, 6]]];
console.log(nested.flat()); // [1, 2, 3, 4, [5, 6]]
console.log(nested.flat(2)); // [1, 2, 3, 4, 5, 6]
```

#### Array.prototype.flatMap()
**Purpose**: Maps each element and flattens the result into a new array.

```javascript
const arr = [1, 2, 3];
const doubled = arr.flatMap(x => [x, x * 2]);
console.log(doubled); // [1, 2, 2, 4, 3, 6]
```

#### Array.prototype.findIndex()
**Purpose**: Returns the index of the first element that satisfies the provided testing function.

```javascript
const numbers = [10, 20, 30, 40];
const index = numbers.findIndex(num => num > 25);
console.log(index); // 2
```

#### Array.prototype.indexOf() / lastIndexOf()
**Purpose**: Returns the first/last index at which a given element can be found.

```javascript
const fruits = ['apple', 'banana', 'orange', 'banana'];
console.log(fruits.indexOf('banana')); // 1
console.log(fruits.lastIndexOf('banana')); // 3
console.log(fruits.indexOf('grape')); // -1 (not found)
```

#### Array.from()
**Purpose**: Creates a new array from an array-like or iterable object.

```javascript
// From string
const arr1 = Array.from('hello');
console.log(arr1); // ['h', 'e', 'l', 'l', 'o']

// From array-like object
const arr2 = Array.from({ length: 5 }, (_, i) => i * 2);
console.log(arr2); // [0, 2, 4, 6, 8]

// From NodeList
const divs = Array.from(document.querySelectorAll('div'));
```

#### Array.isArray()
**Purpose**: Determines whether the passed value is an Array.

```javascript
console.log(Array.isArray([1, 2, 3])); // true
console.log(Array.isArray('hello')); // false
console.log(Array.isArray({})); // false
```

#### Array.of()
**Purpose**: Creates a new Array instance with a variable number of arguments.

```javascript
console.log(Array.of(1, 2, 3)); // [1, 2, 3]
console.log(Array.of(7)); // [7]
console.log(Array.of(1, 2, 3, 4, 5)); // [1, 2, 3, 4, 5]
```

#### Object.keys()
**Purpose**: Returns an array of a given object's own enumerable property names.

```javascript
const obj = { a: 1, b: 2, c: 3 };
console.log(Object.keys(obj)); // ['a', 'b', 'c']
```

#### Object.values()
**Purpose**: Returns an array of a given object's own enumerable property values.

```javascript
const obj = { a: 1, b: 2, c: 3 };
console.log(Object.values(obj)); // [1, 2, 3]
```

#### Object.entries()
**Purpose**: Returns an array of a given object's own enumerable property [key, value] pairs.

```javascript
const obj = { a: 1, b: 2, c: 3 };
console.log(Object.entries(obj)); // [['a', 1], ['b', 2], ['c', 3]]
```

#### Object.assign()
**Purpose**: Copies all enumerable own properties from one or more source objects to a target object.

```javascript
const target = { a: 1, b: 2 };
const source = { b: 3, c: 4 };
const result = Object.assign(target, source);
console.log(result); // { a: 1, b: 3, c: 4 }
```

#### Object.freeze()
**Purpose**: Freezes an object, preventing new properties from being added and existing properties from being modified.

```javascript
const obj = { name: 'John' };
Object.freeze(obj);
obj.age = 30; // Won't work in strict mode
console.log(obj); // { name: 'John' }
```

#### Object.fromEntries()
**Purpose**: Transforms a list of key-value pairs into an object.

```javascript
const entries = [['a', 1], ['b', 2], ['c', 3]];
const obj = Object.fromEntries(entries);
console.log(obj); // { a: 1, b: 2, c: 3 }

// Useful with Object.entries()
const original = { a: 1, b: 2 };
const doubled = Object.fromEntries(
    Object.entries(original).map(([key, value]) => [key, value * 2])
);
console.log(doubled); // { a: 2, b: 4 }
```

#### Object.hasOwnProperty()
**Purpose**: Returns a boolean indicating whether the object has the specified property as its own property.

```javascript
const obj = { name: 'John' };
console.log(obj.hasOwnProperty('name')); // true
console.log(obj.hasOwnProperty('toString')); // false (inherited)
```

#### Object.is()
**Purpose**: Determines whether two values are the same value (handles NaN and -0 correctly).

```javascript
console.log(Object.is('foo', 'foo')); // true
console.log(Object.is(NaN, NaN)); // true (unlike ===)
console.log(Object.is(-0, 0)); // false (unlike ===)
console.log(Object.is({}, {})); // false
```

#### Object.seal()
**Purpose**: Seals an object, preventing new properties from being added and marking all existing properties as non-configurable.

```javascript
const obj = { name: 'John' };
Object.seal(obj);
obj.name = 'Jane'; // Works
obj.age = 30; // Won't work (can't add new properties)
delete obj.name; // Won't work (can't delete)
```

#### Object.create()
**Purpose**: Creates a new object with the specified prototype object and properties.

```javascript
const person = {
    greet: function() {
        return `Hello, I'm ${this.name}`;
    }
};

const john = Object.create(person);
john.name = 'John';
console.log(john.greet()); // "Hello, I'm John"
```

#### String.prototype.split()
**Purpose**: Divides a string into an ordered list of substrings and returns them as an array.

```javascript
const str = 'apple,banana,orange';
const fruits = str.split(',');
console.log(fruits); // ['apple', 'banana', 'orange']
```

#### String.prototype.replace()
**Purpose**: Returns a new string with some or all matches of a pattern replaced by a replacement.

```javascript
const str = 'Hello World';
const newStr = str.replace('World', 'JavaScript');
console.log(newStr); // 'Hello JavaScript'
```

#### String.prototype.substring()
**Purpose**: Returns the part of the string between the start and end indexes.

```javascript
const str = 'Hello World';
const sub = str.substring(0, 5);
console.log(sub); // 'Hello'
```

#### String.prototype.trim()
**Purpose**: Removes whitespace from both ends of a string.

```javascript
const str = '  Hello World  ';
const trimmed = str.trim();
console.log(trimmed); // 'Hello World'
```

#### String.prototype.toUpperCase() / toLowerCase()
**Purpose**: Converts a string to uppercase/lowercase.

```javascript
const str = 'Hello World';
console.log(str.toUpperCase()); // 'HELLO WORLD'
console.log(str.toLowerCase()); // 'hello world'
```

#### String.prototype.includes()
**Purpose**: Determines whether one string may be found within another string.

```javascript
const str = 'Hello World';
console.log(str.includes('World')); // true
```

#### String.prototype.startsWith() / endsWith()
**Purpose**: Determines whether a string begins/ends with the characters of a specified string.

```javascript
const str = 'Hello World';
console.log(str.startsWith('Hello')); // true
console.log(str.endsWith('World')); // true
```

#### String.prototype.match()
**Purpose**: Retrieves the result of matching a string against a regular expression.

```javascript
const str = 'The quick brown fox';
const regex = /[a-z]+/g;
console.log(str.match(regex)); // ['he', 'quick', 'brown', 'fox']
```

#### String.prototype.search()
**Purpose**: Searches for a match between a regular expression and a string, returning the index of the first match.

```javascript
const str = 'Hello World';
console.log(str.search('World')); // 6
console.log(str.search(/world/i)); // 6 (case insensitive)
```

#### String.prototype.replaceAll()
**Purpose**: Replaces all occurrences of a string or pattern with a replacement string.

```javascript
const str = 'Hello World World';
console.log(str.replaceAll('World', 'JavaScript')); // "Hello JavaScript JavaScript"

// With regex (global flag required)
const str2 = 'apple apple';
console.log(str2.replaceAll(/apple/g, 'orange')); // "orange orange"
```

#### String.prototype.indexOf() / lastIndexOf()
**Purpose**: Returns the index of the first/last occurrence of a substring within a string.

```javascript
const str = 'Hello World Hello';
console.log(str.indexOf('Hello')); // 0
console.log(str.lastIndexOf('Hello')); // 12
console.log(str.indexOf('JavaScript')); // -1 (not found)
```

#### String.prototype.repeat()
**Purpose**: Constructs and returns a new string containing the specified number of copies of the string.

```javascript
const str = 'Hello ';
console.log(str.repeat(3)); // "Hello Hello Hello "
```

#### String.prototype.padStart() / padEnd()
**Purpose**: Pads the current string with another string until the resulting string reaches the given length.

```javascript
const str = '5';
console.log(str.padStart(4, '0')); // "0005"
console.log(str.padEnd(4, '0')); // "5000"
```

#### Number.isInteger()
**Purpose**: Determines whether the passed value is an integer.

```javascript
console.log(Number.isInteger(5)); // true
console.log(Number.isInteger(5.1)); // false
```

#### Number.parseFloat() / parseInt()
**Purpose**: Parses a string argument and returns a floating point number/integer.

```javascript
console.log(Number.parseFloat('3.14')); // 3.14
console.log(Number.parseInt('42px')); // 42
```

### Math Methods

#### Math.random()
**Purpose**: Returns a pseudo-random number between 0 and 1.

```javascript
const random = Math.random();
console.log(random); // 0.123456789 (example)
```

#### Math.floor() / Math.ceil() / Math.round()
**Purpose**: Returns the largest/smallest integer less/greater than or equal to a number, or rounds to nearest integer.

```javascript
console.log(Math.floor(4.7)); // 4
console.log(Math.ceil(4.1)); // 5
console.log(Math.round(4.5)); // 5
```

#### Math.max() / Math.min()
**Purpose**: Returns the largest/smallest of zero or more numbers.

```javascript
console.log(Math.max(1, 2, 3)); // 3
console.log(Math.min(1, 2, 3)); // 1
```

### Date Methods

#### Creating Date Objects
**Purpose**: Represents a single moment in time.

```javascript
// Current date/time
const now = new Date();

// Specific date
const date1 = new Date('2023-01-15');
const date2 = new Date(2023, 0, 15); // Year, month (0-indexed), day
const date3 = new Date(1642204800000); // Timestamp (milliseconds)

// Date string formats
const date4 = new Date('January 15, 2023');
const date5 = new Date('01/15/2023');
```

#### Date.getDate() / getMonth() / getFullYear()
**Purpose**: Get date components.

```javascript
const date = new Date('2023-01-15');

console.log(date.getDate());      // 15 (day of month)
console.log(date.getMonth());     // 0 (month, 0-indexed - January is 0)
console.log(date.getFullYear());  // 2023
console.log(date.getDay());       // 0 (day of week, Sunday is 0)
```

#### Date.getHours() / getMinutes() / getSeconds()
**Purpose**: Get time components.

```javascript
const date = new Date();

console.log(date.getHours());    // Current hour (0-23)
console.log(date.getMinutes());  // Current minute (0-59)
console.log(date.getSeconds());  // Current second (0-59)
console.log(date.getMilliseconds()); // Milliseconds (0-999)
```

#### Date.setDate() / setMonth() / setFullYear()
**Purpose**: Set date components.

```javascript
const date = new Date();

date.setDate(15);      // Set day of month
date.setMonth(5);      // Set month (June, 0-indexed)
date.setFullYear(2024); // Set year
```

#### Date.getTime() / valueOf()
**Purpose**: Get timestamp in milliseconds since January 1, 1970.

```javascript
const date = new Date();
const timestamp = date.getTime(); // Milliseconds since epoch
console.log(timestamp);

// Compare dates
const date1 = new Date('2023-01-01');
const date2 = new Date('2023-01-15');
const diff = date2.getTime() - date1.getTime(); // Difference in milliseconds
const daysDiff = diff / (1000 * 60 * 60 * 24); // Convert to days
```

#### Date.toISOString() / toLocaleString()
**Purpose**: Convert date to string formats.

```javascript
const date = new Date();

console.log(date.toISOString());        // "2023-01-15T10:30:00.000Z"
console.log(date.toLocaleString());     // "1/15/2023, 10:30:00 AM" (localized)
console.log(date.toLocaleDateString()); // "1/15/2023"
console.log(date.toLocaleTimeString()); // "10:30:00 AM"
console.log(date.toString());           // "Sun Jan 15 2023 10:30:00 GMT+0000"
```

#### Date.now()
**Purpose**: Returns current timestamp in milliseconds.

```javascript
const timestamp = Date.now(); // Current timestamp
console.log(timestamp);

// Performance timing
const start = Date.now();
// ... some code ...
const end = Date.now();
console.log(`Execution time: ${end - start}ms`);
```

#### Date.parse()
**Purpose**: Parses a date string and returns timestamp.

```javascript
const timestamp = Date.parse('2023-01-15');
console.log(timestamp); // Milliseconds since epoch
```

#### Date Formatting Patterns
**Purpose**: Common date formatting patterns.

```javascript
const date = new Date();

// Custom formatting function
function formatDate(date) {
    const year = date.getFullYear();
    const month = String(date.getMonth() + 1).padStart(2, '0');
    const day = String(date.getDate()).padStart(2, '0');
    return `${year}-${month}-${day}`;
}

console.log(formatDate(date)); // "2023-01-15"

// Format with time
function formatDateTime(date) {
    const hours = String(date.getHours()).padStart(2, '0');
    const minutes = String(date.getMinutes()).padStart(2, '0');
    const seconds = String(date.getSeconds()).padStart(2, '0');
    return `${formatDate(date)} ${hours}:${minutes}:${seconds}`;
}
```

---

## DOM Manipulation

### Selecting Elements

#### document.querySelector() / querySelectorAll()
**Purpose**: Selects the first element / all elements matching a CSS selector.

```javascript
// Select single element
const element = document.querySelector('.my-class');
const elementId = document.querySelector('#my-id');
const elementTag = document.querySelector('div');

// Select all elements
const elements = document.querySelectorAll('.my-class');
const elementsTag = document.querySelectorAll('div');

// NodeList is array-like but not an array
elements.forEach(el => console.log(el));
const array = Array.from(elements); // Convert to array
```

#### document.getElementById() / getElementsByClassName() / getElementsByTagName()
**Purpose**: Classic DOM selection methods.

```javascript
// Get element by ID
const element = document.getElementById('my-id');

// Get elements by class name (returns HTMLCollection)
const elements = document.getElementsByClassName('my-class');

// Get elements by tag name (returns HTMLCollection)
const divs = document.getElementsByTagName('div');

// HTMLCollection is live (updates automatically)
// Convert to array if needed
const array = Array.from(elements);
```

### Creating Elements

#### document.createElement() / createTextNode()
**Purpose**: Creates new DOM elements and text nodes.

```javascript
// Create element
const div = document.createElement('div');
div.textContent = 'Hello World';

// Create text node
const text = document.createTextNode('Hello World');

// Append to document
document.body.appendChild(div);
```

### Modifying Elements

#### innerHTML / textContent / innerText
**Purpose**: Sets or gets HTML/text content of an element.

```javascript
const element = document.querySelector('.my-class');

// innerHTML - parses HTML
element.innerHTML = '<strong>Hello</strong> World'; // Renders HTML

// textContent - plain text (safer)
element.textContent = '<strong>Hello</strong> World'; // Shows as text

// innerText - respects styling (e.g., hidden elements)
element.innerText = 'Hello World';
```

#### appendChild() / removeChild()
**Purpose**: Adds or removes child elements.

```javascript
const parent = document.querySelector('.parent');
const child = document.createElement('div');

// Append child
parent.appendChild(child);

// Remove child
parent.removeChild(child);

// Modern way to remove
child.remove(); // Direct removal
```

#### insertBefore() / insertAdjacentHTML()
**Purpose**: Inserts elements at specific positions.

```javascript
const parent = document.querySelector('.parent');
const newElement = document.createElement('div');
const referenceElement = document.querySelector('.reference');

// Insert before reference element
parent.insertBefore(newElement, referenceElement);

// Insert adjacent HTML
element.insertAdjacentHTML('beforebegin', '<div>Before</div>');
element.insertAdjacentHTML('afterbegin', '<div>After Begin</div>');
element.insertAdjacentHTML('beforeend', '<div>Before End</div>');
element.insertAdjacentHTML('afterend', '<div>After End</div>');
```

### Element Attributes

#### getAttribute() / setAttribute() / removeAttribute()
**Purpose**: Manages element attributes.

```javascript
const element = document.querySelector('a');

// Get attribute
const href = element.getAttribute('href');

// Set attribute
element.setAttribute('href', 'https://example.com');
element.setAttribute('data-id', '123');

// Remove attribute
element.removeAttribute('href');

// Data attributes
element.dataset.id = '123'; // Sets data-id attribute
console.log(element.dataset.id); // "123"
```

### Class Manipulation

#### classList.add() / remove() / toggle() / contains()
**Purpose**: Manages CSS classes on elements.

```javascript
const element = document.querySelector('.my-class');

// Add class
element.classList.add('new-class', 'another-class');

// Remove class
element.classList.remove('old-class');

// Toggle class
element.classList.toggle('active'); // Adds if missing, removes if present

// Check if class exists
if (element.classList.contains('active')) {
    console.log('Element is active');
}

// Replace class
element.classList.replace('old-class', 'new-class');
```

### Style Manipulation

#### style.property
**Purpose**: Directly modifies CSS styles.

```javascript
const element = document.querySelector('.my-class');

// Set individual styles
element.style.color = 'red';
element.style.backgroundColor = 'blue';
element.style.fontSize = '16px';

// Set multiple styles at once
element.style.cssText = 'color: red; background-color: blue;';

// Get computed style
const computedStyle = window.getComputedStyle(element);
console.log(computedStyle.color);
```

### Element Properties

#### Common Element Properties
**Purpose**: Access and modify element properties.

```javascript
const element = document.querySelector('input');

// Form elements
element.value = 'New Value';
element.disabled = true;
element.checked = true; // For checkboxes/radio buttons

// General properties
element.id = 'new-id';
element.className = 'new-class';
element.href = 'https://example.com'; // For anchor tags
element.src = 'image.jpg'; // For images

// Get parent/children
const parent = element.parentElement;
const children = element.children; // HTMLCollection
const firstChild = element.firstElementChild;
const lastChild = element.lastElementChild;
const nextSibling = element.nextElementSibling;
const previousSibling = element.previousElementSibling;
```

---

## Event Handling

### addEventListener() / removeEventListener()
**Purpose**: Attaches or removes event listeners.

```javascript
const button = document.querySelector('button');

// Add event listener
button.addEventListener('click', function(event) {
    console.log('Button clicked!');
});

// With arrow function
button.addEventListener('click', (event) => {
    console.log('Button clicked!');
});

// Named function (can be removed later)
function handleClick(event) {
    console.log('Button clicked!');
}
button.addEventListener('click', handleClick);

// Remove event listener
button.removeEventListener('click', handleClick);

// Event listener options
button.addEventListener('click', handleClick, {
    once: true,        // Fire only once
    passive: true,     // Never call preventDefault()
    capture: true      // Use capture phase
});
```

### Common Event Types

#### Mouse Events
**Purpose**: Handle mouse interactions.

```javascript
const element = document.querySelector('.my-element');

// Click event
element.addEventListener('click', (e) => {
    console.log('Clicked');
});

// Double click
element.addEventListener('dblclick', (e) => {
    console.log('Double clicked');
});

// Mouse down/up
element.addEventListener('mousedown', (e) => {
    console.log('Mouse down');
});

element.addEventListener('mouseup', (e) => {
    console.log('Mouse up');
});

// Mouse enter/leave (doesn't bubble)
element.addEventListener('mouseenter', (e) => {
    console.log('Mouse entered');
});

element.addEventListener('mouseleave', (e) => {
    console.log('Mouse left');
});

// Mouse over/out (bubbles)
element.addEventListener('mouseover', (e) => {
    console.log('Mouse over');
});

element.addEventListener('mouseout', (e) => {
    console.log('Mouse out');
});

// Mouse move
element.addEventListener('mousemove', (e) => {
    console.log(`Mouse at: ${e.clientX}, ${e.clientY}`);
});
```

#### Keyboard Events
**Purpose**: Handle keyboard input.

```javascript
const input = document.querySelector('input');

// Key down
input.addEventListener('keydown', (e) => {
    console.log('Key pressed:', e.key);
    console.log('Key code:', e.keyCode);
    console.log('Code:', e.code);
});

// Key up
input.addEventListener('keyup', (e) => {
    console.log('Key released:', e.key);
});

// Key press (deprecated, use keydown)
input.addEventListener('keypress', (e) => {
    console.log('Key pressed:', e.key);
});

// Common key checks
input.addEventListener('keydown', (e) => {
    if (e.key === 'Enter') {
        console.log('Enter key pressed');
    }
    if (e.key === 'Escape') {
        console.log('Escape key pressed');
    }
    if (e.ctrlKey && e.key === 's') {
        e.preventDefault(); // Prevent default save
        console.log('Ctrl+S pressed');
    }
});
```

#### Form Events
**Purpose**: Handle form interactions.

```javascript
const form = document.querySelector('form');
const input = document.querySelector('input');

// Submit event
form.addEventListener('submit', (e) => {
    e.preventDefault(); // Prevent form submission
    console.log('Form submitted');
});

// Input event (fires on every change)
input.addEventListener('input', (e) => {
    console.log('Input value:', e.target.value);
});

// Change event (fires when value changes and loses focus)
input.addEventListener('change', (e) => {
    console.log('Value changed:', e.target.value);
});

// Focus events
input.addEventListener('focus', (e) => {
    console.log('Input focused');
});

input.addEventListener('blur', (e) => {
    console.log('Input lost focus');
});
```

### Event Object Properties

#### Common Event Properties
**Purpose**: Access event information.

```javascript
element.addEventListener('click', (event) => {
    // Target element
    console.log(event.target);        // Element that triggered event
    console.log(event.currentTarget); // Element with event listener
    
    // Event type
    console.log(event.type);          // "click"
    
    // Mouse coordinates
    console.log(event.clientX);       // X coordinate relative to viewport
    console.log(event.clientY);       // Y coordinate relative to viewport
    console.log(event.pageX);         // X coordinate relative to document
    console.log(event.pageY);         // Y coordinate relative to document
    
    // Keyboard modifiers
    console.log(event.shiftKey);      // true if Shift key pressed
    console.log(event.ctrlKey);       // true if Ctrl key pressed
    console.log(event.altKey);        // true if Alt key pressed
    console.log(event.metaKey);       // true if Meta key pressed
    
    // Time
    console.log(event.timeStamp);     // Time when event occurred
});
```

### Event Methods

#### preventDefault() / stopPropagation() / stopImmediatePropagation()
**Purpose**: Controls event behavior.

```javascript
element.addEventListener('click', (event) => {
    // Prevent default behavior
    event.preventDefault(); // Prevents link navigation, form submission, etc.
    
    // Stop event bubbling
    event.stopPropagation(); // Prevents event from bubbling to parent elements
    
    // Stop all listeners on same element
    event.stopImmediatePropagation(); // Prevents other listeners on same element
});
```

### Event Bubbling vs Capturing

#### Event Phases
**Explanation**: Events have three phases: capturing, target, and bubbling.

```javascript
// Bubbling (default) - event bubbles up from target to root
document.body.addEventListener('click', () => {
    console.log('Body clicked (bubbling)');
});

// Capturing - event travels down from root to target
document.body.addEventListener('click', () => {
    console.log('Body clicked (capturing)');
}, true); // true enables capture phase

// Event flow: Capture phase -> Target phase -> Bubbling phase
```

#### Event Delegation
**Purpose**: Attach event listener to parent instead of multiple children.

```javascript
// Instead of attaching to each button
const buttons = document.querySelectorAll('button');
buttons.forEach(button => {
    button.addEventListener('click', handleClick);
});

// Use event delegation
const container = document.querySelector('.container');
container.addEventListener('click', (event) => {
    if (event.target.tagName === 'BUTTON') {
        handleClick(event);
    }
});

// More flexible with classes
container.addEventListener('click', (event) => {
    if (event.target.classList.contains('my-button')) {
        handleClick(event);
    }
});
```

### Inline Event Handlers vs addEventListener

#### Comparison
**Purpose**: Different ways to attach events.

```javascript
// Inline (not recommended)
<button onclick="handleClick()">Click</button>

// addEventListener (recommended)
button.addEventListener('click', handleClick);

// Differences:
// - Inline: Only one handler per event
// - addEventListener: Multiple handlers possible
// - Inline: Global scope pollution
// - addEventListener: Better separation of concerns
```

**Key Points**:
- Always use `addEventListener` instead of inline handlers
- Event delegation improves performance for dynamic content
- Use `preventDefault()` to stop default browser behavior
- Use `stopPropagation()` carefully, only when necessary
- Understanding bubbling vs capturing is crucial for complex UIs

---

## Advanced Topics

### 1. Generators
**Explanation**: Functions that can be paused and resumed, allowing for custom iteration and control flow.

```javascript
function* numberGenerator() {
    yield 1;
    yield 2;
    yield 3;
}

const gen = numberGenerator();
console.log(gen.next().value); // 1
console.log(gen.next().value); // 2
```

### 2. Proxy
**Explanation**: Creates a proxy for an object that can intercept and redefine fundamental operations.

```javascript
const target = { name: 'John' };
const proxy = new Proxy(target, {
    get: function(obj, prop) {
        return prop in obj ? obj[prop] : 'Not found';
    }
});
console.log(proxy.name); // 'John'
console.log(proxy.age); // 'Not found'
```

### 3. WeakMap / WeakSet
**Explanation**: Collections that hold weak references to objects, allowing garbage collection.

```javascript
const wm = new WeakMap();
const obj = {};
wm.set(obj, 'value');
console.log(wm.get(obj)); // 'value'
```

### 4. Symbol
**Explanation**: A primitive data type that represents a unique identifier.

```javascript
const sym1 = Symbol('description');
const sym2 = Symbol('description');
console.log(sym1 === sym2); // false (always unique)
```

### 5. Iterators
**Explanation**: Objects that define a sequence and potentially a return value when it has completed.

```javascript
const iterable = {
    [Symbol.iterator]() {
        let step = 0;
        return {
            next() {
                step++;
                if (step === 1) return { value: 'hello', done: false };
                if (step === 2) return { value: 'world', done: false };
                return { done: true };
            }
        };
    }
};

for (const value of iterable) {
    console.log(value); // 'hello', 'world'
}
```

---

## Modern ES Features

### 1. Optional Chaining (`?.`)
**Explanation**: Allows you to safely access nested object properties without worrying about intermediate values being null or undefined.

```javascript
const user = {
    name: 'John',
    address: {
        city: 'NYC'
    }
};

// Safe property access
console.log(user?.address?.city); // "NYC"
console.log(user?.address?.street); // undefined (not error)

// Safe method calls
const obj = {
    method: function() {
        return 'Hello';
    }
};
console.log(obj?.method?.()); // "Hello"
console.log(obj?.missingMethod?.()); // undefined (not error)

// Safe array access
const arr = [1, 2, 3];
console.log(arr?.[0]); // 1
console.log(arr?.[10]); // undefined
```

**Key Points**:
- Returns `undefined` instead of throwing error
- Short-circuits if left side is null/undefined
- Works with properties, methods, and array access

### 2. Nullish Coalescing (`??`)
**Explanation**: Returns the right-hand operand when the left is `null` or `undefined`, otherwise returns the left-hand operand.

```javascript
// Unlike ||, ?? only checks for null/undefined
const value1 = null ?? 'default'; // "default"
const value2 = undefined ?? 'default'; // "default"
const value3 = 0 ?? 'default'; // 0 (not "default")
const value4 = '' ?? 'default'; // "" (not "default")
const value5 = false ?? 'default'; // false (not "default")

// Practical example
const user = {
    name: 'John',
    posts: 0,
    comments: null
};

console.log(user.posts ?? 'Not set'); // 0
console.log(user.comments ?? 'Not set'); // "Not set"
```

**Key Points**:
- Only checks for `null` and `undefined`
- `||` checks for all falsy values (0, '', false, etc.)
- Useful for providing default values

### 3. BigInt
**Explanation**: Represents integers larger than Number.MAX_SAFE_INTEGER.

```javascript
// Creating BigInt
const bigNumber = 9007199254740991n; // n suffix
const bigNumber2 = BigInt(9007199254740991); // BigInt constructor

// Operations
console.log(bigNumber + 1n); // 9007199254740992n
console.log(bigNumber * 2n); // 18014398509481982n

// Cannot mix with regular numbers
// console.log(bigNumber + 1); // TypeError

// Comparison works
console.log(1n === 1); // false (different types)
console.log(1n == 1); // true (coercion)
```

**Key Points**:
- Use `n` suffix or `BigInt()` constructor
- Cannot mix with regular numbers in operations
- Useful for large integers (cryptography, timestamps)

---

## Error Handling

### Try-Catch-Finally
**Explanation**: Allows you to handle errors gracefully without stopping script execution.

```javascript
try {
    // Code that might throw an error
    const result = riskyOperation();
    console.log(result);
} catch (error) {
    // Handle the error
    console.error('Error occurred:', error.message);
} finally {
    // Always executes
    console.log('Cleanup code');
}

// Example with JSON parsing
function parseJSON(jsonString) {
    try {
        return JSON.parse(jsonString);
    } catch (error) {
        console.error('Invalid JSON:', error.message);
        return null;
    }
}
```

### Error Types
**Explanation**: JavaScript has several built-in error types.

```javascript
// TypeError: When value is not of expected type
try {
    null.property;
} catch (error) {
    console.log(error instanceof TypeError); // true
}

// ReferenceError: When variable doesn't exist
try {
    console.log(nonExistentVariable);
} catch (error) {
    console.log(error instanceof ReferenceError); // true
}

// SyntaxError: When code has syntax errors
try {
    eval('invalid syntax }');
} catch (error) {
    console.log(error instanceof SyntaxError); // true
}

// Custom Error
class CustomError extends Error {
    constructor(message) {
        super(message);
        this.name = 'CustomError';
    }
}

throw new CustomError('Something went wrong');
```

### Error Handling Best Practices
```javascript
// 1. Always handle errors in async functions
async function fetchData() {
    try {
        const response = await fetch('/api/data');
        if (!response.ok) {
            throw new Error(`HTTP error! status: ${response.status}`);
        }
        return await response.json();
    } catch (error) {
        console.error('Fetch failed:', error);
        throw error; // Re-throw if needed
    }
}

// 2. Specific error handling
try {
    riskyOperation();
} catch (error) {
    if (error instanceof TypeError) {
        // Handle TypeError specifically
    } else if (error instanceof ReferenceError) {
        // Handle ReferenceError specifically
    } else {
        // Handle other errors
    }
}

// 3. Multiple catch blocks (ES2022)
try {
    // code
} catch (error) {
    if (error instanceof CustomError) {
        // handle CustomError
    } else {
        throw error; // re-throw others
    }
}
```

---

## Object-Oriented Programming

### 1. this Keyword
**Explanation**: The `this` keyword refers to the object that is currently executing the function.

```javascript
// Implicit binding - this refers to the object calling the method
const obj = {
    name: 'John',
    greet: function() {
        console.log(`Hello, ${this.name}`);
    }
};
obj.greet(); // "Hello, John" (this = obj)

// Arrow functions don't have their own 'this'
const obj2 = {
    name: 'Jane',
    greet: () => {
        console.log(`Hello, ${this.name}`); // undefined (lexical this)
    }
};

// this in different contexts
function regularFunction() {
    console.log(this); // window (global) in non-strict mode
}

const arrowFunction = () => {
    console.log(this); // Inherits from outer scope
};
```

### 2. Call, Apply, Bind
**Explanation**: Methods to control the `this` context and pass arguments to functions.

```javascript
const person = { name: 'John' };
function greet(greeting, punctuation) {
    return `${greeting} ${this.name}${punctuation}`;
}

// Call - arguments passed individually
console.log(greet.call(person, 'Hello', '!')); // "Hello John!"

// Apply - arguments passed as array
console.log(greet.apply(person, ['Hi', '?'])); // "Hi John?"

// Bind - returns new function with bound context
const boundGreet = greet.bind(person);
console.log(boundGreet('Hey', '.')); // "Hey John."

// Practical use: Borrowing methods
const numbers = [5, 6, 2, 3, 7];
const max = Math.max.apply(null, numbers); // 7
const maxEs6 = Math.max(...numbers); // 7 (modern way)
```

**Key Points**:
- `call()`: Invokes function with specified this and individual arguments
- `apply()`: Invokes function with specified this and array of arguments
- `bind()`: Returns new function with permanently bound this
- Useful for method borrowing and fixing this context

### 3. Classes
**Explanation**: ES6 classes are syntactic sugar over JavaScript's prototype-based inheritance.

```javascript
class Animal {
    constructor(name) {
        this.name = name;
    }
    
    speak() {
        console.log(`${this.name} makes a sound`);
    }
}

class Dog extends Animal {
    constructor(name, breed) {
        super(name); // Call parent constructor
        this.breed = breed;
    }
    
    speak() {
        console.log(`${this.name} barks`);
    }
}

const dog = new Dog('Buddy', 'Golden Retriever');
dog.speak(); // "Buddy barks"

// Class methods (static)
class MathUtils {
    static add(a, b) {
        return a + b;
    }
}
console.log(MathUtils.add(2, 3)); // 5
```

**Key Points**:
- Classes are syntactic sugar for constructor functions
- `constructor()` method initializes instances
- `extends` keyword for inheritance
- `super()` calls parent constructor/methods
- `static` methods belong to class, not instances

### 4. Prototypes
**Explanation**: Every JavaScript object has a prototype property that allows objects to inherit properties and methods from other objects.

```javascript
// Constructor function
function Person(name) {
    this.name = name;
}

// Adding method to prototype
Person.prototype.greet = function() {
    return `Hello, I'm ${this.name}`;
};

const john = new Person('John');
console.log(john.greet()); // "Hello, I'm John"

// Prototype chain
console.log(john.toString()); // "[object Object]" (from Object.prototype)

// Checking prototype
console.log(Object.getPrototypeOf(john) === Person.prototype); // true
console.log(john instanceof Person); // true

// Prototypal inheritance
function Student(name, grade) {
    Person.call(this, name); // Call parent constructor
    this.grade = grade;
}

Student.prototype = Object.create(Person.prototype);
Student.prototype.constructor = Student;

const student = new Student('Alice', 'A');
console.log(student.greet()); // "Hello, I'm Alice" (inherited)
```

**Key Points**:
- All objects have a prototype chain
- Properties/methods are looked up through the chain
- `Object.create()` creates objects with specified prototype
- Constructor functions use `new` keyword to create instances
- `instanceof` checks prototype chain

### 5. Inheritance Patterns
**Explanation**: Different ways to achieve inheritance in JavaScript.

```javascript
// 1. Prototypal Inheritance (Constructor functions)
function Parent(name) {
    this.name = name;
}
Parent.prototype.sayHello = function() {
    return `Hello from ${this.name}`;
};

function Child(name, age) {
    Parent.call(this, name);
    this.age = age;
}
Child.prototype = Object.create(Parent.prototype);
Child.prototype.constructor = Child;

// 2. ES6 Classes (Syntactic sugar)
class ParentClass {
    constructor(name) {
        this.name = name;
    }
    sayHello() {
        return `Hello from ${this.name}`;
    }
}

class ChildClass extends ParentClass {
    constructor(name, age) {
        super(name);
        this.age = age;
    }
}

// 3. Object composition (Prefer composition over inheritance)
const canSpeak = {
    speak() {
        return `${this.name} is speaking`;
    }
};

const canWalk = {
    walk() {
        return `${this.name} is walking`;
    }
};

const person = Object.assign({ name: 'John' }, canSpeak, canWalk);
```

---

## Advanced Functions

### 1. Closures
**Explanation**: A function that has access to variables in its outer (enclosing) scope even after the outer function returns.

```javascript
function outerFunction(x) {
    return function innerFunction(y) {
        return x + y; // x is "closed over"
    };
}
const addFive = outerFunction(5);
console.log(addFive(3)); // 8

// Practical example: Module pattern
const counter = (function() {
    let privateCounter = 0;
    return {
        increment: function() {
            privateCounter++;
        },
        decrement: function() {
            privateCounter--;
        },
        value: function() {
            return privateCounter;
        }
    };
})();

counter.increment();
counter.increment();
console.log(counter.value()); // 2
```

**Key Points** (from Namaste JavaScript):
- Closures have access to outer function's variables even after outer function returns
- Used for data privacy and encapsulation
- Every function in JavaScript is a closure
- Closures are created at function creation time
- Variables are "remembered" through closure

**Common Closure Patterns**:
```javascript
// 1. Factory Functions
function createMultiplier(multiplier) {
    return function(number) {
        return number * multiplier;
    };
}
const double = createMultiplier(2);
console.log(double(5)); // 10

// 2. Partial Application
function add(a, b, c) {
    return a + b + c;
}
function partialAdd(a) {
    return function(b, c) {
        return add(a, b, c);
    };
}
const add10 = partialAdd(10);
console.log(add10(5, 3)); // 18
```

**Reference**: [MDN - Closures](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures)

### 2. Arrow Functions
**Explanation**: Shorter syntax for writing function expressions, with lexical `this` binding.

```javascript
// Traditional function
const add = function(a, b) {
    return a + b;
};

// Arrow function
const addArrow = (a, b) => a + b;

// Arrow function with block body
const multiply = (a, b) => {
    const result = a * b;
    return result;
};

// Single parameter (parentheses optional)
const square = x => x * x;

// No parameters
const greet = () => console.log('Hello');

// this binding (key difference)
const obj = {
    name: 'John',
    regular: function() {
        console.log(this.name); // "John" (this = obj)
        setTimeout(function() {
            console.log(this.name); // undefined (this = window)
        }, 100);
    },
    arrow: function() {
        console.log(this.name); // "John"
        setTimeout(() => {
            console.log(this.name); // "John" (lexical this)
        }, 100);
    }
};
```

**Key Points**:
- Lexical `this` binding (inherits from parent scope)
- Cannot be used as constructors (no `new`)
- No `arguments` object (use rest parameters)
- Cannot have duplicate parameters
- Implicit return for single expressions

### 3. Higher-Order Functions
**Explanation**: Functions that take other functions as arguments or return functions.

```javascript
// Function as argument
function applyOperation(x, y, operation) {
    return operation(x, y);
}

const add = (a, b) => a + b;
const multiply = (a, b) => a * b;

console.log(applyOperation(5, 3, add)); // 8
console.log(applyOperation(5, 3, multiply)); // 15

// Function as return value
function createValidator(min, max) {
    return function(value) {
        return value >= min && value <= max;
    };
}

const ageValidator = createValidator(18, 65);
console.log(ageValidator(25)); // true
console.log(ageValidator(10)); // false

// Common higher-order functions
const numbers = [1, 2, 3, 4, 5];
const doubled = numbers.map(x => x * 2); // [2, 4, 6, 8, 10]
const evens = numbers.filter(x => x % 2 === 0); // [2, 4]
const sum = numbers.reduce((acc, x) => acc + x, 0); // 15
```

**Key Points**:
- Functions are first-class citizens in JavaScript
- Can be passed as arguments
- Can be returned from functions
- Enables functional programming patterns
- map, filter, reduce are higher-order functions

---

## Type Checking

### typeof Operator
**Explanation**: Returns a string indicating the type of the unevaluated operand.

```javascript
typeof 'hello';        // "string"
typeof 42;             // "number"
typeof true;            // "boolean"
typeof undefined;       // "undefined"
typeof null;            // "object" (historical bug)
typeof {};              // "object"
typeof [];              // "object"
typeof function(){};    // "function"
typeof Symbol();        // "symbol"

// Common gotchas
console.log(typeof null); // "object" (not "null"!)
console.log(typeof []); // "object" (not "array"!)
```

### instanceof Operator
**Explanation**: Tests whether an object is an instance of a constructor.

```javascript
// Built-in types
console.log([] instanceof Array); // true
console.log({} instanceof Object); // true
console.log(new Date() instanceof Date); // true

// Custom classes
class Animal {}
class Dog extends Animal {}

const dog = new Dog();
console.log(dog instanceof Dog); // true
console.log(dog instanceof Animal); // true
console.log(dog instanceof Object); // true

// Functions
function Person() {}
const person = new Person();
console.log(person instanceof Person); // true
```

### Array.isArray()
**Explanation**: Determines whether the passed value is an Array.

```javascript
console.log(Array.isArray([1, 2, 3])); // true
console.log(Array.isArray('hello')); // false
console.log(Array.isArray({})); // false
console.log(Array.isArray(null)); // false
```

### Type Checking Patterns
```javascript
// Comprehensive type checking function
function getType(value) {
    if (value === null) return 'null';
    if (Array.isArray(value)) return 'array';
    return typeof value;
}

// Duck typing (checking for properties/methods)
function isArrayLike(value) {
    return value != null &&
           typeof value.length === 'number' &&
           typeof value[0] !== 'undefined';
}

console.log(isArrayLike([1, 2, 3])); // true
console.log(isArrayLike('hello')); // true
```

---

## Data Structures

### Set
**Explanation**: Collection of unique values. Each value can only occur once.

```javascript
// Creating Set
const mySet = new Set();
mySet.add(1);
mySet.add(2);
mySet.add(2); // Duplicate, ignored
console.log(mySet); // Set(2) {1, 2}

// From array
const setFromArray = new Set([1, 2, 3, 3, 2]);
console.log(setFromArray); // Set(3) {1, 2, 3}

// Set methods
const mySet = new Set([1, 2, 3]);
console.log(mySet.has(2)); // true
console.log(mySet.size); // 3
mySet.delete(2);
mySet.clear(); // Removes all elements

// Iterating Set
for (const value of mySet) {
    console.log(value);
}

// Set to Array
const arr = Array.from(mySet);
const arr2 = [...mySet];

// Use cases: Remove duplicates
const numbers = [1, 2, 2, 3, 3, 3];
const unique = [...new Set(numbers)]; // [1, 2, 3]
```

### Map
**Explanation**: Collection of key-value pairs where keys can be of any type.

```javascript
// Creating Map
const myMap = new Map();
myMap.set('name', 'John');
myMap.set(1, 'one');
myMap.set(true, 'boolean');

// From array of arrays
const mapFromArray = new Map([
    ['name', 'John'],
    ['age', 30]
]);

// Map methods
const myMap = new Map([['a', 1], ['b', 2]]);
console.log(myMap.get('a')); // 1
console.log(myMap.has('a')); // true
console.log(myMap.size); // 2
myMap.delete('a');
myMap.clear();

// Iterating Map
for (const [key, value] of myMap) {
    console.log(key, value);
}

// Keys, values, entries
console.log([...myMap.keys()]); // ['a', 'b']
console.log([...myMap.values()]); // [1, 2]
console.log([...myMap.entries()]); // [['a', 1], ['b', 2]]

// Map vs Object
// Map: Keys can be any type, has size property, iterable
// Object: Keys are strings/symbols, no size property, not directly iterable
```

### When to Use Set vs Array
- **Set**: When you need unique values, fast lookups, or don't care about order
- **Array**: When you need duplicates, order matters, or need array methods

### When to Use Map vs Object
- **Map**: When keys are unknown until runtime, keys are not strings, or need size property
- **Object**: When keys are known at compile time and are strings/symbols

---

## Asynchronous Programming

### 1. Promises
**Explanation**: Objects representing the eventual completion or failure of an asynchronous operation.

```javascript
// Creating a Promise
const promise = new Promise((resolve, reject) => {
    setTimeout(() => {
        const success = true;
        if (success) {
            resolve('Success!');
        } else {
            reject('Error occurred');
        }
    }, 1000);
});

// Using Promises
promise
    .then(result => {
        console.log(result); // "Success!"
        return result.toUpperCase();
    })
    .then(uppercase => {
        console.log(uppercase); // "SUCCESS!"
    })
    .catch(error => {
        console.error('Error:', error);
    })
    .finally(() => {
        console.log('Promise settled');
    });

// Promise states: pending, fulfilled, rejected
```

**Key Points**:
- Promise has three states: pending, fulfilled, rejected
- `.then()` handles successful resolution
- `.catch()` handles errors/rejections
- `.finally()` runs regardless of outcome
- Promises are eagerly executed (start immediately)

### 2. Async/Await
**Explanation**: Syntactic sugar over Promises that makes asynchronous code look and behave more like synchronous code.

```javascript
// Using async/await
async function fetchData() {
    try {
        const response = await fetch('/api/data');
        if (!response.ok) {
            throw new Error(`HTTP error! status: ${response.status}`);
        }
        const data = await response.json();
        return data;
    } catch (error) {
        console.error('Error:', error);
        throw error; // Re-throw if needed
    }
}

// Async function always returns a Promise
async function getData() {
    return 'data';
}
getData().then(data => console.log(data)); // "data"

// Sequential vs Parallel
async function sequential() {
    const user = await fetchUser();
    const posts = await fetchPosts(user.id);
    return { user, posts };
}

async function parallel() {
    const [user, posts] = await Promise.all([
        fetchUser(),
        fetchPosts()
    ]);
    return { user, posts };
}
```

**Key Points**:
- `async` functions always return Promises
- `await` pauses execution until Promise settles
- `await` can only be used inside `async` functions
- Error handling with try/catch
- Makes async code more readable than Promises

### 3. Promise Utilities

#### Promise.all()
**Purpose**: Returns a promise that resolves when all promises resolve, or rejects if any promise rejects.

```javascript
const promise1 = Promise.resolve(1);
const promise2 = Promise.resolve(2);
const promise3 = Promise.resolve(3);

Promise.all([promise1, promise2, promise3])
    .then(values => {
        console.log(values); // [1, 2, 3]
    });

// If any rejects, all rejects
Promise.all([promise1, Promise.reject('error'), promise3])
    .catch(error => {
        console.log(error); // "error"
    });
```

#### Promise.allSettled()
**Purpose**: Returns a promise that resolves after all promises have settled (either fulfilled or rejected).

```javascript
const promise1 = Promise.resolve(1);
const promise2 = Promise.reject('error');
const promise3 = Promise.resolve(3);

Promise.allSettled([promise1, promise2, promise3])
    .then(results => {
        console.log(results);
        // [
        //   { status: 'fulfilled', value: 1 },
        //   { status: 'rejected', reason: 'error' },
        //   { status: 'fulfilled', value: 3 }
        // ]
    });
```

#### Promise.race()
**Purpose**: Returns a promise that resolves or rejects as soon as one of the promises resolves or rejects.

```javascript
const promise1 = new Promise(resolve => setTimeout(() => resolve('first'), 100));
const promise2 = new Promise(resolve => setTimeout(() => resolve('second'), 50));

Promise.race([promise1, promise2])
    .then(value => {
        console.log(value); // "second" (resolves first)
    });
```

#### Promise.any()
**Purpose**: Returns a promise that resolves as soon as any of the promises fulfill, or rejects if all promises reject.

```javascript
const promise1 = Promise.reject('error1');
const promise2 = Promise.resolve('success');
const promise3 = Promise.reject('error2');

Promise.any([promise1, promise2, promise3])
    .then(value => {
        console.log(value); // "success" (first fulfilled)
    });
```

#### Sequential vs Parallel Execution
**Purpose**: Different patterns for executing async operations.
```javascript
// Sequential execution
async function sequential() {
    const result1 = await asyncOperation1();
    const result2 = await asyncOperation2(result1);
    return result2;
}

// Parallel execution with Promise.all()
async function parallel() {
    const [result1, result2] = await Promise.all([
        asyncOperation1(),
        asyncOperation2()
    ]);
    return { result1, result2 };
}

// Parallel execution with Promise.allSettled() (no failures stop execution)
async function parallelSafe() {
    const results = await Promise.allSettled([
        asyncOperation1(),
        asyncOperation2(),
        asyncOperation3()
    ]);
    return results;
}
```

---

## Advanced Concepts

### 1. Hoisting
**Explanation**: Variables and function declarations are moved to the top of their scope during compilation, but only declarations are hoisted, not initializations.

```javascript
console.log(x); // undefined (not ReferenceError)
var x = 5;

// Function declarations are fully hoisted
sayHello(); // "Hello!" (works)
function sayHello() {
    console.log("Hello!");
}

// Let and const are hoisted but in temporal dead zone
console.log(y); // ReferenceError: Cannot access 'y' before initialization
let y = 10;

// Function expressions are NOT hoisted
// sayGoodbye(); // TypeError: sayGoodbye is not a function
var sayGoodbye = function() {
    console.log("Goodbye!");
};
```

**Hoisting Mechanism**:
```javascript
// What you write
console.log(a);
var a = 5;
function test() {
    console.log(b);
    var b = 10;
}

// What JavaScript sees (conceptually)
var a; // Hoisted and initialized with undefined
function test() { // Fully hoisted
    var b; // Hoisted within function scope
    console.log(b);
    b = 10;
}
console.log(a);
a = 5;
```

**Key Points** (from Namaste JavaScript):
- `var` declarations are hoisted and initialized with `undefined`
- `let` and `const` are hoisted but not initialized (Temporal Dead Zone)
- Function declarations are fully hoisted (can be called before declaration)
- Function expressions are not hoisted
- Only declarations are hoisted, not assignments

**Reference**: [MDN - Hoisting](https://developer.mozilla.org/en-US/docs/Glossary/Hoisting)

### 2. Execution Context
**Explanation**: Execution context is the environment where JavaScript code is evaluated and executed. Every function call creates a new execution context.

```javascript
// Global Execution Context
var globalVar = 'global';

function outer() {
    // Function Execution Context for outer()
    var outerVar = 'outer';
    
    function inner() {
        // Function Execution Context for inner()
        var innerVar = 'inner';
        console.log(globalVar); // "global" (from scope chain)
        console.log(outerVar);  // "outer" (from scope chain)
        console.log(innerVar);  // "inner" (local)
    }
    
    inner();
}

outer();
```

**Execution Context Phases**:

```javascript
// Creation Phase (before code execution)
function example() {
    // 1. Variable declarations are hoisted (var = undefined)
    // 2. Function declarations are hoisted (fully)
    // 3. this is determined
    // 4. Outer environment reference is set
    
    console.log(a); // undefined (not ReferenceError)
    var a = 10;
}

// Execution Phase (code runs)
function example() {
    console.log(a); // undefined (from creation phase)
    var a = 10;      // Assignment happens
    console.log(a); // 10
}
```

**Components of Execution Context**:

```javascript
// 1. Variable Environment (var declarations)
function test() {
    var x = 1; // Stored in variable environment
    let y = 2; // Stored in lexical environment
}

// 2. Lexical Environment (let, const, function declarations)
function test() {
    let a = 1;
    const b = 2;
    function inner() {} // All in lexical environment
}

// 3. Scope Chain
function outer() {
    var outerVar = 'outer';
    
    function inner() {
        // Scope chain: inner() -> outer() -> global
        console.log(outerVar); // Found via scope chain
    }
    
    inner();
}

// 4. this Binding
const obj = {
    name: 'John',
    greet: function() {
        console.log(this.name); // this = obj
    }
};
```

**Key Points** (from Namaste JavaScript):
- Two phases: Creation Phase and Execution Phase
- Creation phase sets up memory, hoisting, and scope chain
- Execution phase runs the code line by line
- Each function call creates a new execution context
- Execution contexts form a stack (Execution Context Stack)
- Variable Environment vs Lexical Environment
- Scope chain determines variable access
- `this` binding is determined in creation phase

**Reference**: [MDN - Execution Context](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Control_flow_and_error_handling)

### 3. Event Loop
**Explanation**: JavaScript's mechanism for handling asynchronous operations. Call stack executes synchronous code, while callbacks are queued in task/microtask queues.

```javascript
console.log('1');
setTimeout(() => console.log('2'), 0);
Promise.resolve().then(() => console.log('3'));
console.log('4');
// Output: 1, 4, 3, 2

// More complex example
console.log('Start');
setTimeout(() => console.log('Timeout 1'), 0);
setTimeout(() => console.log('Timeout 2'), 0);
Promise.resolve().then(() => console.log('Promise 1'));
Promise.resolve().then(() => console.log('Promise 2'));
console.log('End');
// Output: Start, End, Promise 1, Promise 2, Timeout 1, Timeout 2
```

**Event Loop Components**:

```javascript
// 1. Call Stack
function first() {
    console.log('first');
    second();
}
function second() {
    console.log('second');
    third();
}
function third() {
    console.log('third');
}
first(); // Stack: first -> second -> third

// 2. Web APIs
setTimeout(() => console.log('timeout'), 0); // Web API handles this
// After timeout, callback goes to Task Queue

// 3. Task Queue (Macrotask Queue)
// Callbacks from: setTimeout, setInterval, DOM events
// Processed after all microtasks

// 4. Microtask Queue
// Callbacks from: Promises, queueMicrotask, MutationObserver
// Higher priority than Task Queue

// 5. Event Loop
// Continuously checks:
// 1. Is call stack empty?
// 2. If yes, process Microtask Queue (all microtasks)
// 3. Then process Task Queue (one task at a time)
// 4. Repeat
```

**Execution Order Example**:

```javascript
console.log('1');

setTimeout(() => console.log('2'), 0);

Promise.resolve().then(() => {
    console.log('3');
    Promise.resolve().then(() => console.log('4'));
});

setTimeout(() => console.log('5'), 0);

console.log('6');

// Output: 1, 6, 3, 4, 2, 5
// Explanation:
// 1. Call stack: 1, 6
// 2. Microtasks: 3, 4 (Promise callbacks)
// 3. Macrotasks: 2, 5 (setTimeout callbacks)
```

**Key Points** (from Namaste JavaScript):
- Call Stack: Executes synchronous code (LIFO - Last In First Out)
- Web APIs: Handle async operations (setTimeout, DOM events, fetch)
- Task Queue (Macrotask): Callbacks from Web APIs (setTimeout, setInterval, DOM events)
- Microtask Queue: Callbacks from Promises (higher priority)
- Event Loop: Continuously checks if call stack is empty, then processes queues
- Microtasks run before Macrotasks
- All microtasks run before next macrotask

**Reference**: [MDN - Event Loop](https://developer.mozilla.org/en-US/docs/Web/JavaScript/EventLoop)

---

## JSON & Regular Expressions

### JSON Methods

#### JSON.parse()
**Explanation**: Parses a JSON string and returns a JavaScript object.

```javascript
const jsonString = '{"name":"John","age":30}';
const obj = JSON.parse(jsonString);
console.log(obj.name); // "John"

// With reviver function
const jsonString = '{"name":"John","dob":"1990-01-01"}';
const obj = JSON.parse(jsonString, (key, value) => {
    if (key === 'dob') {
        return new Date(value);
    }
    return value;
});
```

#### JSON.stringify()
**Purpose**: Converts a JavaScript object to a JSON string.

```javascript
const obj = { name: 'John', age: 30 };
const jsonString = JSON.stringify(obj);
console.log(jsonString); // '{"name":"John","age":30}'

// With replacer function
const obj = { name: 'John', age: 30, password: 'secret' };
const jsonString = JSON.stringify(obj, (key, value) => {
    if (key === 'password') return undefined; // Exclude password
    return value;
});
console.log(jsonString); // '{"name":"John","age":30}'

// With indentation (pretty print)
const jsonString = JSON.stringify(obj, null, 2);
console.log(jsonString); // Formatted JSON

// Limitations
JSON.stringify(undefined); // undefined (not JSON)
JSON.stringify(function() {}); // undefined
JSON.stringify(Symbol()); // undefined
```

---

### Regular Expressions

#### Basic Regex Patterns
**Explanation**: Regular expressions are patterns used to match character combinations in strings.

```javascript
// Creating regex
const regex1 = /pattern/;
const regex2 = new RegExp('pattern');

// Common patterns
/hello/;              // Exact match
/hello/i;             // Case insensitive
/hello/g;             // Global (all matches)
/hello/m;             // Multiline
/^hello/;             // Starts with
/hello$/;             // Ends with
/./;                  // Any character
/\d/;                 // Digit
/\w/;                 // Word character
/\s/;                 // Whitespace
/[abc]/;              // Character class
/[0-9]/;              // Range
/[^abc]/;             // Negated character class
/a|b/;                // OR
/a+/;                 // One or more
/a*/;                 // Zero or more
/a?/;                 // Zero or one
/a{3}/;               // Exactly 3
/a{3,5}/;             // Between 3 and 5
```

#### Regex Methods
```javascript
const str = 'Hello World';
const regex = /hello/i;

// test() - returns boolean
console.log(regex.test(str)); // true

// exec() - returns match array or null
const result = regex.exec(str);
console.log(result); // ['Hello', index: 0, input: 'Hello World', groups: undefined]

// match() - string method
const matches = str.match(/l/g);
console.log(matches); // ['l', 'l', 'l']

// search() - returns index
console.log(str.search(/World/)); // 6

// replace() - replaces matches
console.log(str.replace(/World/, 'JavaScript')); // "Hello JavaScript"

// split() - splits on pattern
console.log('a,b,c'.split(/,/)); // ['a', 'b', 'c']
```

#### Common Regex Patterns
```javascript
// Email validation (simplified)
const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
console.log(emailRegex.test('user@example.com')); // true

// Phone number (US format)
const phoneRegex = /^\d{3}-\d{3}-\d{4}$/;
console.log(phoneRegex.test('123-456-7890')); // true

// Extract numbers
const str = 'Price: $100, Discount: $20';
const numbers = str.match(/\d+/g);
console.log(numbers); // ['100', '20']

// Remove whitespace
const str = '  Hello  World  ';
const trimmed = str.replace(/\s+/g, ' ').trim();
console.log(trimmed); // "Hello World"
```

---

## Web APIs

### Fetch API
**Explanation**: Modern replacement for XMLHttpRequest to make HTTP requests.

```javascript
// Basic GET request
fetch('https://api.example.com/data')
    .then(response => response.json())
    .then(data => console.log(data))
    .catch(error => console.error('Error:', error));

// With async/await
async function fetchData() {
    try {
        const response = await fetch('https://api.example.com/data');
        if (!response.ok) {
            throw new Error(`HTTP error! status: ${response.status}`);
        }
        const data = await response.json();
        return data;
    } catch (error) {
        console.error('Fetch failed:', error);
    }
}

// POST request
fetch('https://api.example.com/data', {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json',
    },
    body: JSON.stringify({ name: 'John', age: 30 })
})
    .then(response => response.json())
    .then(data => console.log(data));

// With headers
fetch('https://api.example.com/data', {
    headers: {
        'Authorization': 'Bearer token123',
        'Content-Type': 'application/json'
    }
});
```

### XMLHttpRequest
**Explanation**: Legacy API for making HTTP requests (predecessor to Fetch API).

```javascript
// GET request
const xhr = new XMLHttpRequest();
xhr.open('GET', 'https://api.example.com/data', true); // async = true

xhr.onload = function() {
    if (xhr.status === 200) {
        const data = JSON.parse(xhr.responseText);
        console.log(data);
    } else {
        console.error('Error:', xhr.status);
    }
};

xhr.onerror = function() {
    console.error('Request failed');
};

xhr.send();

// POST request
const xhrPost = new XMLHttpRequest();
xhrPost.open('POST', 'https://api.example.com/data', true);
xhrPost.setRequestHeader('Content-Type', 'application/json');

xhrPost.onload = function() {
    if (xhrPost.status === 200 || xhrPost.status === 201) {
        const response = JSON.parse(xhrPost.responseText);
        console.log(response);
    }
};

xhrPost.send(JSON.stringify({ name: 'John', age: 30 }));

// With progress tracking
const xhrProgress = new XMLHttpRequest();
xhrProgress.addEventListener('progress', (e) => {
    if (e.lengthComputable) {
        const percentComplete = (e.loaded / e.total) * 100;
        console.log(`Progress: ${percentComplete}%`);
    }
});

xhrProgress.open('GET', 'https://api.example.com/data');
xhrProgress.send();

// XMLHttpRequest States
// 0: UNSENT - request not initialized
// 1: OPENED - connection opened
// 2: HEADERS_RECEIVED - request received
// 3: LOADING - processing request
// 4: DONE - request finished and response ready

xhr.addEventListener('readystatechange', () => {
    if (xhr.readyState === 4) {
        console.log('Request completed');
    }
});
```

**XMLHttpRequest vs Fetch API**:
- **XMLHttpRequest**: Older, callback-based, more verbose
- **Fetch**: Modern, Promise-based, cleaner syntax
- **XMLHttpRequest**: Better for progress tracking, older browser support
- **Fetch**: Better for modern JavaScript, automatic JSON parsing, cleaner error handling

### LocalStorage / SessionStorage
**Explanation**: Web Storage API for storing data in the browser.

```javascript
// LocalStorage (persists until cleared)
localStorage.setItem('username', 'John');
console.log(localStorage.getItem('username')); // "John"
localStorage.removeItem('username');
localStorage.clear(); // Remove all

// SessionStorage (persists until tab closes)
sessionStorage.setItem('theme', 'dark');
console.log(sessionStorage.getItem('theme')); // "dark"

// Storing objects
const user = { name: 'John', age: 30 };
localStorage.setItem('user', JSON.stringify(user));
const retrieved = JSON.parse(localStorage.getItem('user'));

// Limitations
// - Only stores strings
// - ~5-10MB limit
// - Synchronous (blocks main thread)
// - Same-origin policy
```

### URLSearchParams
**Explanation**: Utility for working with URL query strings.

```javascript
// Creating from string
const params = new URLSearchParams('name=John&age=30');
console.log(params.get('name')); // "John"
console.log(params.get('age')); // "30"

// Creating from object
const params = new URLSearchParams({ name: 'John', age: '30' });
console.log(params.toString()); // "name=John&age=30"

// Adding parameters
params.append('city', 'NYC');
params.set('age', '31'); // Update existing
params.delete('city');

// Iterating
for (const [key, value] of params) {
    console.log(key, value);
}
```

### FormData
**Explanation**: API for working with form data, especially useful for file uploads.

```javascript
// Creating from form
const form = document.querySelector('form');
const formData = new FormData(form);

// Creating manually
const formData = new FormData();
formData.append('name', 'John');
formData.append('file', fileInput.files[0]);

// Sending with fetch
fetch('/api/upload', {
    method: 'POST',
    body: formData
});

// Reading values
console.log(formData.get('name')); // "John"
console.log([...formData.entries()]); // [['name', 'John'], ...]
```

---

## Quick Reference

### Common Interview Questions
1. **What's the difference between `==` and `===`?**
   - `==` performs type coercion, `===` does not
   - `'5' == 5` is true, `'5' === 5` is false

2. **What's the difference between `let`, `const`, and `var`?**
   - `var`: function-scoped, hoisted
   - `let`: block-scoped, not hoisted
   - `const`: block-scoped, not hoisted, cannot be reassigned

3. **What's the difference between `null` and `undefined`?**
   - `undefined`: variable declared but not assigned
   - `null`: intentional absence of value

4. **What's the difference between `map()` and `forEach()`?**
   - `map()` returns a new array
   - `forEach()` returns undefined

### Memory Tips
- **Hoisting**: "Declarations go up, assignments stay down"
- **Closures**: "Functions remember their birth environment"
- **Event Loop**: "Synchronous first, then microtasks, then macrotasks"
- **this**: "Depends on how the function is called"

---

## Interview-Specific Scenarios

### Tricky `this` Scenarios
```javascript
// Scenario 1: Method assignment
const obj = {
    name: 'John',
    greet: function() {
        console.log(this.name);
    }
};
const greet = obj.greet;
greet(); // undefined (this is window/global)

// Scenario 2: Arrow functions
const obj2 = {
    name: 'Jane',
    greet: () => {
        console.log(this.name); // undefined (lexical this)
    }
};

// Scenario 3: Callback functions
const obj3 = {
    name: 'Bob',
    greet: function() {
        setTimeout(function() {
            console.log(this.name); // undefined (this is window)
        }, 100);
    }
};
```

### Closure Interview Questions
```javascript
// Classic closure loop problem
for (var i = 0; i < 3; i++) {
    setTimeout(() => console.log(i), 100); // 3, 3, 3
}

// Solutions:
// 1. Using let
for (let i = 0; i < 3; i++) {
    setTimeout(() => console.log(i), 100); // 0, 1, 2
}

// 2. Using closure
for (var i = 0; i < 3; i++) {
    (function(j) {
        setTimeout(() => console.log(j), 100); // 0, 1, 2
    })(i);
}
```

### Promise Chain Scenarios
```javascript
// Promise chaining vs async/await
function fetchUser(id) {
    return fetch(`/api/users/${id}`)
        .then(response => response.json())
        .then(user => {
            return fetch(`/api/posts/${user.id}`);
        })
        .then(response => response.json());
}

// Equivalent with async/await
async function fetchUserAsync(id) {
    const userResponse = await fetch(`/api/users/${id}`);
    const user = await userResponse.json();
    const postsResponse = await fetch(`/api/posts/${user.id}`);
    return postsResponse.json();
}
```

---

## Common Interview Questions

### 1. What's the difference between `==` and `===`?
```javascript
console.log(5 == '5');   // true (type coercion)
console.log(5 === '5');  // false (strict equality)

// Tricky examples
console.log(null == undefined);  // true
console.log(null === undefined); // false
console.log([] == false);       // true
console.log([] === false);      // false
```

### 2. Explain the difference between `let`, `const`, and `var`
```javascript
// var: function-scoped, hoisted, can be redeclared
function testVar() {
    console.log(x); // undefined
    var x = 5;
    var x = 10; // allowed
}

// let: block-scoped, hoisted but in TDZ, cannot be redeclared
function testLet() {
    // console.log(y); // ReferenceError
    let y = 5;
    // let y = 10; // SyntaxError
}

// const: block-scoped, must be initialized, cannot be reassigned
const z = 5;
// z = 10; // TypeError
```

### 3. What's the difference between `null` and `undefined`?
```javascript
let a; // undefined
let b = null; // null

console.log(typeof a);      // "undefined"
console.log(typeof b);      // "object" (historical bug)
console.log(a == b);        // true
console.log(a === b);       // false
```

### 4. Explain the difference between `map()`, `filter()`, and `reduce()`
```javascript
const numbers = [1, 2, 3, 4, 5];

// map: transforms each element
const doubled = numbers.map(x => x * 2); // [2, 4, 6, 8, 10]

// filter: selects elements based on condition
const evens = numbers.filter(x => x % 2 === 0); // [2, 4]

// reduce: reduces array to single value
const sum = numbers.reduce((acc, curr) => acc + curr, 0); // 15
```

### 5. What's the difference between `forEach()` and `map()`?
```javascript
const arr = [1, 2, 3];

// forEach: executes function for each element, returns undefined
const result1 = arr.forEach(x => x * 2); // undefined

// map: creates new array with transformed elements
const result2 = arr.map(x => x * 2); // [2, 4, 6]
```

### 6. Explain the difference between `some()` and `every()`
```javascript
const numbers = [1, 2, 3, 4, 5];

// some: returns true if ANY element passes test
const hasEven = numbers.some(x => x % 2 === 0); // true

// every: returns true if ALL elements pass test
const allPositive = numbers.every(x => x > 0); // true
```

### 7. What's the difference between `slice()` and `splice()`?
```javascript
const arr = [1, 2, 3, 4, 5];

// slice: returns new array (non-mutating)
const sliced = arr.slice(1, 3); // [2, 3]
console.log(arr); // [1, 2, 3, 4, 5] (unchanged)

// splice: modifies original array (mutating)
const spliced = arr.splice(1, 2, 'a', 'b'); // [2, 3]
console.log(arr); // [1, 'a', 'b', 4, 5] (modified)
```

### 8. Explain the difference between `call()`, `apply()`, and `bind()`
```javascript
function greet(greeting, punctuation) {
    return `${greeting} ${this.name}${punctuation}`;
}

const person = { name: 'John' };

// call: arguments passed individually
greet.call(person, 'Hello', '!'); // "Hello John!"

// apply: arguments passed as array
greet.apply(person, ['Hi', '?']); // "Hi John?"

// bind: returns new function with bound context
const boundGreet = greet.bind(person);
boundGreet('Hey', '.'); // "Hey John."
```

### 9. What's the difference between `Object.keys()`, `Object.values()`, and `Object.entries()`?
```javascript
const obj = { a: 1, b: 2, c: 3 };

Object.keys(obj);    // ['a', 'b', 'c']
Object.values(obj);  // [1, 2, 3]
Object.entries(obj); // [['a', 1], ['b', 2], ['c', 3]]
```

### 10. Explain the difference between `setTimeout()` and `setInterval()`
```javascript
// setTimeout: executes once after delay
setTimeout(() => console.log('Hello'), 1000);

// setInterval: executes repeatedly at intervals
const intervalId = setInterval(() => console.log('Hello'), 1000);
clearInterval(intervalId); // stop the interval
```

### 11. What's the difference between `null` and `undefined`?
```javascript
let a; // undefined
let b = null; // null

console.log(typeof a);      // "undefined"
console.log(typeof b);      // "object" (historical bug)
console.log(a == b);        // true
console.log(a === b);       // false
```

### 12. Explain Optional Chaining (`?.`) and Nullish Coalescing (`??`)
```javascript
// Optional Chaining: Safe property access
const user = { address: { city: 'NYC' } };
console.log(user?.address?.city); // "NYC"
console.log(user?.address?.street); // undefined (not error)

// Nullish Coalescing: Default values for null/undefined only
const value1 = null ?? 'default'; // "default"
const value2 = 0 ?? 'default'; // 0 (not "default")
const value3 = '' ?? 'default'; // "" (not "default")
const value4 = false ?? 'default'; // false (not "default")
```

### 13. What's the difference between `Promise.all()` and `Promise.allSettled()`?
```javascript
const p1 = Promise.resolve(1);
const p2 = Promise.reject('error');
const p3 = Promise.resolve(3);

// Promise.all() - fails fast if any reject
Promise.all([p1, p2, p3])
    .catch(error => console.log(error)); // "error"

// Promise.allSettled() - waits for all
Promise.allSettled([p1, p2, p3])
    .then(results => {
        // Returns all results regardless of success/failure
        console.log(results);
    });
```

### 14. Explain the difference between `Set` and `Array`
```javascript
// Set: Unique values only
const set = new Set([1, 2, 2, 3]);
console.log(set); // Set(3) {1, 2, 3}

// Array: Can have duplicates
const arr = [1, 2, 2, 3];
console.log(arr); // [1, 2, 2, 3]

// Use Set when you need uniqueness
const unique = [...new Set([1, 2, 2, 3])]; // [1, 2, 3]
```

### 15. What's the difference between `Map` and `Object`?
```javascript
// Map: Keys can be any type, has size property, iterable
const map = new Map();
map.set(1, 'one');
map.set(true, 'boolean');
console.log(map.size); // 2

// Object: Keys are strings/symbols, no size property
const obj = {};
obj[1] = 'one'; // Key becomes string "1"
obj[true] = 'boolean'; // Key becomes string "true"
```

### 16. Explain `typeof` and `instanceof`
```javascript
// typeof: Returns type as string
console.log(typeof 'hello'); // "string"
console.log(typeof null); // "object" (bug!)
console.log(typeof []); // "object"

// instanceof: Checks if object is instance of constructor
console.log([] instanceof Array); // true
console.log({} instanceof Object); // true
console.log([] instanceof Object); // true (inheritance chain)
```

### 17. What's the difference between `try-catch` and `Promise.catch()`?
```javascript
// try-catch: Synchronous error handling
try {
    riskyOperation();
} catch (error) {
    console.error(error);
}

// Promise.catch(): Asynchronous error handling
promise
    .then(result => console.log(result))
    .catch(error => console.error(error));

// Both with async/await
async function test() {
    try {
        const result = await promise;
        console.log(result);
    } catch (error) {
        console.error(error);
    }
}
```

### 18. Explain `JSON.parse()` and `JSON.stringify()`
```javascript
// JSON.parse(): String to object
const jsonString = '{"name":"John","age":30}';
const obj = JSON.parse(jsonString);
console.log(obj.name); // "John"

// JSON.stringify(): Object to string
const obj = { name: 'John', age: 30 };
const jsonString = JSON.stringify(obj);
console.log(jsonString); // '{"name":"John","age":30}'

// Limitations
JSON.stringify(undefined); // undefined
JSON.stringify(function() {}); // undefined
JSON.stringify(Symbol()); // undefined
```

---

## Advanced Interview Scenarios

### 1. Implement a debounce function
```javascript
function debounce(func, delay) {
    let timeoutId;
    return function(...args) {
        clearTimeout(timeoutId);
        timeoutId = setTimeout(() => func.apply(this, args), delay);
    };
}

// Usage
const debouncedSearch = debounce((query) => {
    console.log('Searching for:', query);
}, 300);
```

### 2. Implement a throttle function
```javascript
function throttle(func, limit) {
    let inThrottle;
    return function(...args) {
        if (!inThrottle) {
            func.apply(this, args);
            inThrottle = true;
            setTimeout(() => inThrottle = false, limit);
        }
    };
}
```

### 3. Implement a deep clone function
```javascript
function deepClone(obj) {
    if (obj === null || typeof obj !== 'object') return obj;
    if (obj instanceof Date) return new Date(obj);
    if (obj instanceof Array) return obj.map(item => deepClone(item));
    if (typeof obj === 'object') {
        const cloned = {};
        Object.keys(obj).forEach(key => {
            cloned[key] = deepClone(obj[key]);
        });
        return cloned;
    }
}
```

### 4. Implement a curry function
```javascript
function curry(fn) {
    return function curried(...args) {
        if (args.length >= fn.length) {
            return fn.apply(this, args);
        }
        return function(...nextArgs) {
            return curried.apply(this, args.concat(nextArgs));
        };
    };
}

// Usage
const add = (a, b, c) => a + b + c;
const curriedAdd = curry(add);
console.log(curriedAdd(1)(2)(3)); // 6
```

---

## Memory Tips & Quick Reference

### Hoisting Rules
- **Function declarations**: Fully hoisted
- **var**: Hoisted and initialized with `undefined`
- **let/const**: Hoisted but in Temporal Dead Zone

### Event Loop Priority
1. Call Stack (synchronous code)
2. Microtask Queue (Promises, queueMicrotask)
3. Task Queue (setTimeout, setInterval, DOM events)

### `this` Binding Rules
1. **Default binding**: `this` = global object (or undefined in strict mode)
2. **Implicit binding**: `this` = object calling the method
3. **Explicit binding**: `this` = object passed to call/apply/bind
4. **New binding**: `this` = newly created object
5. **Arrow functions**: Lexical `this` (inherited from parent scope)

### Common Gotchas
- `typeof null` returns `"object"` (historical bug)
- `NaN === NaN` is `false`
- `0.1 + 0.2 !== 0.3` (floating point precision)
- `[] + []` returns `""` (empty string)
- `{} + {}` returns `"[object Object][object Object]"`
- `Array.isArray()` needed to check for arrays (not `typeof`)
- `Object.is()` handles `NaN` and `-0` correctly (unlike `===`)

### Promise Methods Quick Reference
- **Promise.all()**: All succeed or first failure stops all
- **Promise.allSettled()**: Waits for all, returns all results
- **Promise.race()**: First to resolve/reject wins
- **Promise.any()**: First success wins, rejects only if all fail

### Set vs Array vs Map vs Object
- **Set**: Unique values, fast lookup, no duplicates
- **Array**: Ordered, duplicates allowed, array methods
- **Map**: Any key type, has size, iterable
- **Object**: String keys, no size, not directly iterable

### Modern ES Features
- **Optional Chaining (`?.`)**: Safe property access, returns `undefined` on null/undefined
- **Nullish Coalescing (`??`)**: Default only for `null`/`undefined` (not falsy values)
- **BigInt**: Large integers, use `n` suffix or `BigInt()` constructor

---

*Good luck with your JavaScript interview! 🚀*
