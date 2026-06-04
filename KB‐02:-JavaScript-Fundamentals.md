# JavaScript Documentation for Beginners

## 1. What is JavaScript?

JavaScript (JS) is a programming language used to create interactive web pages and applications.

- HTML provides the structure.
- CSS provides the design.
- JavaScript provides the behavior and functionality.

### Example

```html
<!DOCTYPE html>
<html>
<head>
    <title>My First JavaScript</title>
</head>
<body>

<h1>Hello World</h1>

<script>
    alert("Welcome to JavaScript!");
</script>

</body>
</html>
```

When the page loads, a popup message appears.

---

# 2. Adding JavaScript to HTML

## Internal JavaScript

```html
<script>
    console.log("Hello JavaScript");
</script>
```

## External JavaScript

### index.html

```html
<script src="app.js"></script>
```

### app.js

```javascript
console.log("External JavaScript File");
```

---

# 3. JavaScript Output Methods

## Console Output

```javascript
console.log("Hello");
```

Output:

```text
Hello
```

## Alert Box

```javascript
alert("Welcome");
```

## Writing to HTML

```

<p id="demo"></p>

<script>
document.getElementById("demo").innerHTML = "Hello World";
</script>
```

```

<p id="demo"></p>
<script>
window.addEventListener('load', () => {
    document.getElementById("demo").innerHTML = "Hello from JavaScript!";
});
<script>
```

---

# 4. Variables

Variables store data.

## Using let

```javascript
let name = "John";
console.log(name);
```

## Using const

```javascript
const pi = 3.14159;
console.log(pi);
```

Cannot be changed later.

## Using var

```javascript
var age = 20;
console.log(age);
```

Older method.

---

# 5. Data Types

## String

```javascript
let name = "Anand";
```

## Number

```javascript
let marks = 95;
```

## Boolean

```javascript
let passed = true;
```

## Undefined

```javascript
let city;
console.log(city);
```

## Null

```javascript
let value = null;
```

## Object

```javascript
let student = {
    name: "Anand",
    age: 16
};

console.log(student);
```

## Array

```javascript
let subjects = ["Maths", "Physics", "Chemistry"];
console.log(subjects);
```

---

# 6. Operators

## Arithmetic Operators

```javascript
let a = 10;
let b = 5;

console.log(a + b);
console.log(a - b);
console.log(a * b);
console.log(a / b);
console.log(a % b);
```

Output:

```text
15
5
50
2
0
```

## Comparison Operators

```javascript
console.log(10 > 5);
console.log(10 < 5);
console.log(10 == "10");
console.log(10 === "10");
```

Output:

```text
true
false
true
false
```

## Logical Operators

```javascript
let age = 20;

console.log(age > 18 && age < 30);
console.log(age > 18 || age < 10);
console.log(!(age > 18));
```

---

# 7. User Input

## Prompt

```javascript
let name = prompt("Enter your name");

console.log(name);
```

---

# 8. Conditional Statements

## if Statement

```javascript
let age = 18;

if(age >= 18){
    console.log("Eligible");
}
```

## if else

```javascript
let age = 15;

if(age >= 18){
    console.log("Eligible");
}
else{
    console.log("Not Eligible");
}
```

## if else if

```javascript
let marks = 75;

if(marks >= 90){
    console.log("A Grade");
}
else if(marks >= 70){
    console.log("B Grade");
}
else{
    console.log("C Grade");
}
```

app.js code

```
let a=10;
let b=200;  

let sum=a*b;

if(sum>10000){
    window.addEventListener('load', () => { document.getElementById("demo").innerHTML = `The sum is ${sum}! is Greater`; });
}
else{
    window.addEventListener('load', () => { document.getElementById("demo").innerHTML = `The sum is ${sum}! is lesser`; });
}


```
---

# 9. Switch Statement

```javascript
let day = 3;

switch(day){
    case 1:
        console.log("Monday");
        break;

    case 2:
        console.log("Tuesday");
        break;

    case 3:
        console.log("Wednesday");
        break;

    default:
        console.log("Invalid");
}
```

---

# 10. Loops

## for Loop

```javascript
for(let i=1;i<=5;i++){
    console.log(i);
}
```

Output:

```text
1
2
3
4
5
```

app.js code

```

// 1. Array of data
const fruits = ["Apple", "Banana", "Orange", "Mango"];

// 2. Create a temporary empty string variable
let htmlList = "";

// 3. Loop through the array to build the HTML string
for (let i = 0; i < fruits.length; i++) {
    htmlList += `<li>${fruits[i]}</li>`; // Append a list item each turn
  
}

window.addEventListener('load', () => { document.getElementById("demo").innerHTML = `<ul>${htmlList}</ul>`;});
```
## while Loop

```javascript
let i = 1;

while(i <= 5){
    console.log(i);
    i++;
}
```

## do while Loop

```javascript
let i = 1;

do{
    console.log(i);
    i++;
}
while(i <= 5);
```

---

# 11. Functions

## Simple Function

```javascript
function greet(){
    console.log("Welcome");
}

greet();
```

## Function with Parameters

```javascript
function add(a,b){
    return a+b;
}

console.log(add(10,20));
```

Output:

```text
30
```

index.html

```
<!DOCTYPE html>
<html>
<head>
    <title>My First JavaScript</title>
    <script src="app.js" ></script>
</head>
<body>

<h1>Hello World</h1>

<p id="demo"></p>

<button onclick="greetUser('Alex')">Greet Alex</button>
<button onclick="greetUser('Emily')">Greet Emily</button>
<button onclick="greetUser('Michael')">Greet Michael</button>



</body>
</html>

```

app.js

```
function greetUser(username) {
    document.getElementById("demo").innerHTML = `Hello, <b>${username}</b>! Welcome back.`;
}
```

## Arrow Function

```javascript
const multiply = (a,b) => {
    return a*b;
};

console.log(multiply(5,4));
```

---

# 12. Arrays

## Creating Array

```javascript
let fruits = ["Apple","Mango","Orange"];
```

## Accessing Elements

```javascript
console.log(fruits[0]);
```

## Add Element

```javascript
fruits.push("Banana");

console.log(fruits);
```

## Remove Element

```javascript
fruits.pop();

console.log(fruits);
```

## Loop Through Array

```javascript
let fruits = ["Apple","Mango","Orange"];

for(let fruit of fruits){
    console.log(fruit);
}
```

---

# 13. Objects

```javascript
let student = {
    name:"Anand",
    age:16,
    city:"Chennai"
};

console.log(student.name);
console.log(student.age);
```

---

# 14. String Methods

```javascript
let name = "JavaScript";
```

Length

```javascript
console.log(name.length);
```

Uppercase

```javascript
console.log(name.toUpperCase());
```

Lowercase

```javascript
console.log(name.toLowerCase());
```

Substring

```javascript
console.log(name.substring(0,4));
```

---

# 15. Math Functions

```javascript
console.log(Math.round(4.7));
console.log(Math.floor(4.7));
console.log(Math.ceil(4.2));
console.log(Math.random());
```

---

# 16. Date Object

```javascript
let today = new Date();

console.log(today);
```

Current Year

```javascript
console.log(today.getFullYear());
```

Current Month

```javascript
console.log(today.getMonth()+1);
```

---

# 17. DOM Manipulation

DOM stands for Document Object Model.

JavaScript can modify HTML elements dynamically.

```html
<!DOCTYPE html>
<html>
<body>

<h1 id="title">Old Title</h1>

<button onclick="changeText()">
Change
</button>

<script>

function changeText(){
    document.getElementById("title")
            .innerHTML = "New Title";
}

</script>

</body>
</html>
```

---

# 18. Event Handling

## Button Click

```html
<button onclick="showMessage()">
Click Me
</button>

<script>

function showMessage(){
    alert("Button Clicked");
}

</script>
```

## Mouse Over

```html
<p onmouseover="hover()">
Move Mouse Here
</p>

<script>

function hover(){
    console.log("Mouse Over");
}

</script>
```

---

# 19. Form Validation

```html
<input type="text" id="username">

<button onclick="validate()">
Submit
</button>

<script>

function validate(){

    let user =
    document.getElementById("username").value;

    if(user === ""){
        alert("Enter Username");
    }
    else{
        alert("Success");
    }
}

</script>
```

index.html

```
<!DOCTYPE html>
<html>
<head>
    <title>My First JavaScript</title>
    <script src="app.js" ></script>
</head>
<body>
<h1>Hello World</h1>
<p id="demo"></p>

<button onclick="greetUser('Alex')">Greet Alex</button>
<button onclick="greetUser('Emily')">Greet Emily</button>
<button onclick="greetUser('Michael')">Greet Michael</button>

<input type="text" id="username">
<button onclick="validate()"> Submit </button>

</body>
</html>

```

app.js

```

function greetUser(username) {
    document.getElementById("demo").innerHTML = `Hello, <b>${username}</b>! Welcome back.`;
}

function validate(){

    let user = document.getElementById("username").value;

    if(user === ""){
        alert("Enter Username");
    }
    else{
        alert("Success");
    }
}

```
---

# 20. Mini Project 1: Calculator

```html
<!DOCTYPE html>
<html>
<body>

<input id="num1">
<input id="num2">

<button onclick="calculate()">
Add
</button>

<h2 id="result"></h2>

<script>

function calculate(){

    let a =
    Number(document.getElementById("num1").value);

    let b =
    Number(document.getElementById("num2").value);

    document.getElementById("result")
    .innerHTML = a+b;
}

</script>

</body>
</html>
```

---

# 21. Mini Project 2: Digital Clock

```html
<!DOCTYPE html>
<html>
<body>

<h1 id="clock"></h1>

<script>

setInterval(()=>{

    let time =
    new Date().toLocaleTimeString();

    document.getElementById("clock")
    .innerHTML = time;

},1000);

</script>

</body>
</html>
```

---

# 22. Mini Project 3: To-Do List

```html
<!DOCTYPE html>
<html>
<body>

<input id="task">

<button onclick="addTask()">
Add
</button>

<ul id="list"></ul>

<script>

function addTask(){

    let task =
    document.getElementById("task").value;

    let li =
    document.createElement("li");

    li.innerHTML = task;

    document.getElementById("list")
    .appendChild(li);
}

</script>

</body>
</html>
```

