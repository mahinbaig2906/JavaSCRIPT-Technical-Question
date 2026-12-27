### JavaScript Technical Mock Interview Questions and Answers
## Subject: JavaScript
## Topic: Technical Interview Preparation

--------------------
## 1. Part 1: JavaScript Basics
### Q1. What is JavaScript?
**Answer:** JavaScript is a programming language used to make websites interactive and dynamic. It is used for animations, form validation and button clicks.
## Example:
console.log("Hello World");

## Q2. What is the difference between var, let and const?
## Answer:
• var: Can be redeclared and updated.
• let: Can be updated but not redeclared in the same scope.
• const: Cannot be reassigned.
## Example:
var a = 10; let b = 20; const c = 30;

### Q3. What are the data types in JavaScript?
## Answer: JavaScript has 8 data types:
1. String
2. Number
3. Boolean
4. Undefined
5. Null
6. BigInt
7. Symbol
8. Object

### Q4. What is the difference between == and ===?
## Answer:
== checks values after type conversion when needed.
=== checks both value and data type without type conversion.
## Example:
console.log(5 == "5");  // true
console.log(5 === "5"); // false

### 5. What is the difference between null and undefined?
## Answer:
undefined: A variable has been declared but no value has been assigned.
null: Represents an intentionally empty value.
## Example:
let a;
let b = null;

console.log(a); // undefined
console.log(b); // null
----

## 2. Part 2: Functions and ES6
### 6. What is a function in JavaScript?
## Answer: 
A function is a block of code designed to perform a particular task. We can reuse a function whenever needed.
## Example:
function add(a, b) {
    return a + b;
}

console.log(add(10, 20));
---

### 7. What is the difference between normal functions and arrow functions?
## Answer:
Normal functions use the function keyword.
Arrow functions use the => symbol.
Arrow functions do not have their own this keyword.
## Example:
// Normal function
function add(a, b) {
    return a + b;
}

// Arrow function
const sum = (a, b) => a + b;

console.log(sum(10, 20));
---

### 8. What is hoisting in JavaScript?
## Answer: 
Hoisting is JavaScript's behaviour of processing variable and function declarations before executing the code.
## Example:
console.log(a);
var a = 10;

// Output: undefined
---

### 9. What are template literals in JavaScript?
## Answer:
Template literals allow us to use variables and expressions inside strings. They use backticks (`).
## Example:
let name = "Rahul";
console.log(Hello ${name});
---

### 10. What is destructuring in JavaScript?
## Answer: 
Destructuring is an ES6 feature that allows us to extract values from arrays or properties from objects into variables.
## Example:
let fruits = ["Apple", "Mango"];

let [a, b] = fruits;

console.log(a); // Apple
console.log(b); // Mango
---

## 3. Part 3: Arrays and Objects
### 11. What is an array in JavaScript?
## Answer:
An array is a collection of multiple values stored in a single variable. Array indexing starts from 0.
## Example:
let fruits = ["Apple", "Mango", "Banana"];

console.log(fruits[0]); // Apple
---

### 12. What is the difference between map(), filter(), and reduce()?
## Answer:
- map(): Creates a new array by transforming every element.   
- filter(): Creates a new array containing elements that satisfy a condition.  
- reduce(): Reduces array elements to a single accumulated value.
## Example:
let numbers = [1, 2, 3, 4, 5];

let a = numbers.map(n => n * 2);
let b = numbers.filter(n => n > 2);
let c = numbers.reduce((sum, n) => sum + n, 0);

console.log(a); // [2, 4, 6, 8, 10]
console.log(b); // [3, 4, 5]
console.log(c); // 15
---

### 13. What is an object in JavaScript?
## Answer:
An object is a collection of key-value pairs. It is used to store related data and properties.
## Example:
let student = {
    name: "Rahul",
    age: 20,
    city: "Hyderabad"
};

console.log(student.name)
-------

### 14. What is the difference between dot notation and bracket notation?
## Answer:
Both are used to access object properties.
Dot notation uses a dot (.).
Bracket notation uses square brackets ([]).
## Example:
let student = {
    name: "Rahul"
};

console.log(student.name);
console.log(student["name"]);
----

### 15. What is the difference between forEach() and map()?
## Answer:
forEach() executes a function for every array element and returns undefined.
map() executes a function for every array element and returns a new array.
## Example:
let numbers = [1, 2, 3];

numbers.forEach(n => console.log(n));

let result = numbers.map(n => n * 2);

console.log(result);
--


## 4. Part 4: DOM, API and Promises
### 16. What is DOM in JavaScript?
## Answer: 
DOM stands for Document Object Model. It represents an HTML document as a tree of objects. JavaScript uses the DOM to access and change HTML elements, content, and styles.
## Example:
document.getElementById("demo").innerHTML = "Hello";

---

### 17. What are the different ways to select HTML elements using JavaScript?
## Answer: 
We can select HTML elements using the following methods:
getElementById()
getElementsByClassName()
getElementsByTagName()
querySelector()
querySelectorAll()
## Example:
document.getElementById("demo");

document.querySelector(".box");

document.querySelectorAll("p");
---

### 18. What is an API, and how do you fetch data from an API?
## Answer:
API stands for Application Programming Interface. It allows two software applications to communicate with each other.
We can use the fetch() method to get data from an API.
## Example:
fetch("https://jsonplaceholder.typicode.com/users")
    .then(response => response.json())
    .then(data => console.log(data))
    .catch(error => console.log(error));
-----

#### 19. What is a Promise in JavaScript? Explain its three states.
## Answer: 
A Promise is an object used to handle asynchronous operations in JavaScript.
It has three states:
Pending – The operation is still running.
Fulfilled – The operation completed successfully.
Rejected – The operation failed.
## Example:
let promise = new Promise((resolve, reject) => {
    resolve("Success");
});

promise.then(result => console.log(result));
---------

### 20. What is the difference between localStorage, sessionStorage, and cookies?
## Answer:
localStorage: Stores data in the browser with no automatic expiry.
sessionStorage: Stores data for the current browser tab session.
cookies: Store small amounts of data and can be sent to the server with HTTP requests, depending on their settings.
## Example:
// localStorage
localStorage.setItem("name", "Rahul");

// sessionStorage
sessionStorage.setItem("age", "20");

// Get data
console.log(localStorage.getItem("name"));
--

## Part 5: Advanced JavaScript Concepts
### 21. What is the difference between synchronous and asynchronous JavaScript?
## Answer:
Synchronous JavaScript executes code one line at a time.
Asynchronous JavaScript allows certain operations to complete later without blocking the rest of the program.
## Example:
console.log("First");

setTimeout(() => {
    console.log("Second");
}, 2000);

console.log("Third");
Output:
First
Third
Second
--------

### 22. What is a callback function?
## Answer:
A callback is a function passed as an argument to another function and executed later or when needed.
## Example:
function greet(name, callback) {
    console.log("Hello " + name);
    callback();
}

function message() {
    console.log("Welcome!");
}

greet("Rahul", message);
----

### 23. What is async and await in JavaScript?
## Answer: 
async and await are ES6-related modern JavaScript syntax (introduced in ES2017) used to handle asynchronous operations more easily.
async makes a function return a Promise.
await waits for a Promise to settle before continuing inside the async function.
## Example:
async function getData() {
    let response = await fetch(
        "https://jsonplaceholder.typicode.com/users"
    );

    let data = await response.json();

    console.log(data);
}

getData();
--------

### 24. What is the difference between spread and rest operators?
## Answer:
Spread (...) expands elements of an array or object.
Rest (...) collects multiple values into a single array or object.
## Example:
// Spread
let a = [1, 2, 3];
let b = [...a, 4, 5];

console.log(b);

// Rest
function add(...numbers) {
    return numbers.reduce((a, b) => a + b, 0);
}

console.log(add(10, 20, 30));
--------


### 25. What is the difference between slice() and splice()?
## Answer:
slice() returns a portion of an array without changing the original array.
splice() adds, removes or replaces elements and changes the original array.
## Example:
let arr = [10, 20, 30, 40];

console.log(arr.slice(1, 3));

arr.splice(1, 2);

console.log(arr);
Output:
[20, 30]
[10, 40]

## Part 6: DOM and JavaScript Events
### 26. What is an event in JavaScript?
## Answer:
An event is an action that happens in a webpage, such as clicking a button, typing on a keyboard or moving a mouse.
## Example:

document.getElementById("btn")
.addEventListener("click", function() {
    alert("Button clicked!");
});
----------


### 27. What is event bubbling in JavaScript?
## Answer:
Event bubbling is a process in which an event starts from the target element and moves upward through its parent elements.
## Example:
document.getElementById("child")
.addEventListener("click", function() {
    console.log("Child clicked");
});

document.getElementById("parent")
.addEventListener("click", function() {
    console.log("Parent clicked");
});
---

### 28. What is the difference between innerHTML and textContent?
## Answer:
innerHTML gets or changes HTML content, including HTML elements.
textContent gets or changes only text content.
## Example:
let box = document.getElementById("demo");

box.innerHTML = "<b>Hello</b>";

box.textContent = "Hello World";
-------

### Part 7: JavaScript Concepts
## 29. What is the difference between local scope and global scope?
## Answer:
Global scope: A variable declared outside functions or blocks can be accessed throughout its applicable scope.
Local scope: A variable declared inside a function or block is accessible only within that scope.
## Example:
let a = 10; // Global scope

function demo() {
    let b = 20; // Local scope

    console.log(a);
    console.log(b);
}

demo();

### 30. What is closure in JavaScript?
## Answer:
A closure is a function that remembers and accesses variables from its outer function even after the outer function has finished executing.
## Example:
function outer() {
    let count = 0;

    return function inner() {
        count++;
        console.log(count);
    };
}

let result = outer();

result(); // 1
result(); // 2
