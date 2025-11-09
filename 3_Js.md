## Basic Level JavaScript

#### 1. What is JavaScript?

Answer: JavaScript is a high level interpreted programming language used to create dynamic and interactive effects on web pages.

#### 2. What is variable in Js? Explain it.

Ans:- In JavaScript, a variable is a container for storing data values.

```javascript
//=>var can redeclare and reassign
var x = 10;
var x = 5;

//=>let cannot be redeclare but can reassign.
let y = 5;
let y = 20; // not possible to redeclare in same scope
y = 10; // possible to reassign.
console.log(y);

//=> const can not be reassigned and redeclare
const z = "Jhone de";
const z = "Nabila";
z = "habib";

//=>  Example
function example() {
  if (true) {
    var x = 10;
    let y = 20;
    const z = 30;

    console.log(x); // Output: 10
    console.log(y); // Output: 20
    console.log(z); // Output: 30
  }

  console.log(x); // Output: 10 (var is function-scoped)
  // console.log(y); // Error: y is not defined (let is block-scoped)
  // console.log(z); // Error: z is not defined (const is block-scoped)
}

example();
/*
Key Differences

=> Scope:
var is function-scoped.
let and const are block-scoped.
=>  Reassignment:
var and let can be reassigned.
const cannot be reassigned.
=> Hoisting:
var is hoisted and initialized with undefined.
let and const are hoisted but not initialized.
Accessing them before declaration results in a ReferenceError.

*/
```

#### 3. What is operators in Js? Explain it.?

Ans:In JavaScript, operators are symbols used to perform operations on variables and values.

```javascript
//1. Arrithmatic Operators
//....................................
// => Arithmetic operators are used to perform mathematical calculations.

//a.Addition (+)
let sum = 5 + 3; // sum equals 8

//b.Subtraction(-)
let difference = 10 - 5; // difference equals 5

//c.Multiplication (*)
let product = 4 * 6; // product equals 24

//d.Division (/)
let quotient = 12 / 3; // quotient equals 4

//e.Modulus (%)
let remainder = 15 % 4; // remainder equals 3

//g.Increment (++): Increases the value of a variable by 1.
let count = 5;
count++; // count now equals 6

//h.Decrement (--): Decreases the value of a variable by 1.

// 2.Assignment Operators
//........................

//a.Assignment (=): Assigns a value to a variable.
let x = 10;

//b.Addition assignment (+=): Adds a value to a variable and assigns the result to the variable.
let a = 5;
a += 3; // equivalent to: a = a + 3; // a now equals 8

//c.Subtraction assignment (-=): Subtracts a value from a variable and assigns the result to the variable
let b = 10;
b -= 4; // equivalent to: b = b - 4; // b now equals 6

//d.Multiplication assignment (*=): Multiplies a variable by a value and assigns the result to the variable.
let c = 2;
c *= 5; // equivalent to: c = c * 5; // c now equals 10

//e.Division assignment (/=): Divides a variable by a value and assigns the result to the variable.
let d = 20;
d /= 4; // equivalent to: d = d / 4; // d now equals 5

// 3. Comparison Operators
//Comparison operators are used to compare values.
//..............................
// a. Equal to (==): Checks if two operands are equal.
console.log(5 == 5); // Output: true

// b. Not equal to (!=): Checks if two operands are not equal.
console.log(5 != 3); // Output: true

// c. Strict equal to (===): Checks if two operands are equal and of the same type.
console.log(5 === "5"); // Output: false

// d. Strict not equal to (!==): Checks if two operands are not equal and/or not of the same type.
console.log(5 !== "5"); // Output: true

//e.Greater than (>): Checks if the left operand is greater than the right operand.
console.log(10 > 5); // Output: true

//f.Less than (<): Checks if the left operand is less than the right operand.
console.log(3 < 8); // Output: true

//g.Greater than or equal to (>=): Checks if the left operand is greater than or equal to the right operand.
console.log(7 >= 7); // Output: true

//h.Less than or equal to (<=): Checks if the left operand is less than or equal to the right operand.
console.log(4 <= 3); // Output: false

// 4. Logical Operators
//=> Logical operators are used to combine conditional statements.
//...............................
//a.Logical AND (&&): Returns true if both operands are true.
console.log(true && false); // Output: false

//b.Logical OR (||): Returns true if at least one operand is true.
console.log(true || false); // Output: true

//c.Logical NOT (!): Returns the opposite boolean value of the operand.
console.log(!true); // Output: false
```

#### 4. What are data types? Explain it.

Answer: The basic data types are String, Number, Boolean,Array, Object, Null,Undefined, and Symbole.

```javascript
//=>Example of Mixed Data Types

let name = "Alice"; // String
let age = 28; // Number
let isAdmin = false; // Boolean
let friends = ["Bob", "Carol"]; // Array (Object)
let address = {
  street: "123 Main St",
  city: "Anytown",
}; // Object
let favoriteColor = null; // Null
let role; // Undefined

console.log(typeof name); // Output: string
console.log(typeof age); // Output: number
console.log(typeof isAdmin); // Output: boolean
console.log(typeof friends); // Output: object
console.log(typeof address); // Output: object
console.log(typeof favoriteColor); // Output: object (quirk in typeof null)
console.log(typeof role); // Output: undefined

// 1.Primitive Data Types
//=>Primative data types are basic data types predefined by the language,they are immutable and store  actual values.
//Examples: Number, String, Boolean, Undefined, Null, Symbol, BigInt.
let age = 25; // Number
let name = "Alice"; // String
let isStudent = true; // Boolean
let middleName; // Undefined
let car = null; // Null
let id = Symbol("id"); // Symbol
let bigNumber = BigInt(12345678901234567890); // BigInt

//2.Non-Primitive
//=>Non-Primitive data type  are complex data types that store references to values and they are mutable.

//Examples: Object, Array, Function.
let person = {
  firstName: "John",
  lastName: "Doe",
  age: 30,
};
console.log(person.firstName); // Output: John

/* 
=> Storage:

=> Primitive data types store the actual value directly in the variable.
=> Reference data types store a reference (or address) to the value in memory.

=> Mutability:

=> Primitive data types are immutable. Once a primitive value is created, it cannot be changed.
=> Reference data types are mutable. The contents of objects and arrays can be modified.

=> Copying:

=> When you copy a primitive data type, you create a new copy of the value.
=> When you copy a reference data type, you copy the reference, not the actual value.
=> Thus, changes to one reference will affect the other.

*/
// => Primitive
let x = 10;
let y = x;
y = 20;
console.log(x); // 10 (x remains unchanged)

//=> Reference
let obj1 = { a: 1 };
let obj2 = obj1;
obj2.a = 2;
console.log(obj1.a); // 2 (obj1 is affected by changes to obj2)
```

#### 5.What is function in Js? Explain it.?

Answer: In JavaScript, a function is a block of code designed to perform a particular task. A function is executed when it is invoked or called

```javascript
//1. Defining Function
//=> There are several ways to define functions in JavaScript:
//a. Function Declaretion :A function declaration defines a named function.
function greet(name) {
  return `Hello, ${name}!`;
}

let greeting = greet("Alice"); // Calling the function
console.log(greeting); // Output: Hello, Alice!

//b. Function Expression : A function expression defines a function inside an expression, and it can be anonymous.
let greet = function (name) {
  return `Hello, ${name}!`;
};

let greeting = greet("Bob"); // Calling the function
console.log(greeting); // Output: Hello, Bob!
//c. Arrow Function (ES6+):Arrow functions provide a shorter syntax for writing functions and do not have their own this, arguments, super, or new.target.
let greet = (name) => {
  return `Hello, ${name}!`;
};

let greeting = greet("Charlie"); // Calling the function
console.log(greeting); // Output: Hello, Charlie!
//If the function body has only a single statement, you can omit the braces and the return keyword
let greet = (name) => `Hello, ${name}!`;

let greeting = greet("Dave"); // Calling the function
console.log(greeting); // Output: Hello, Dave!

//2. Parameters and Arguments
//=> Functions can accept parameters, which act as placeholders for the values (arguments) that are passed when the function is called.
function add(a, b) {
  return a + b;
}

let sum = add(3, 4); // Calling the function with arguments
console.log(sum); // Output: 7

//3.Default Parameters
//=> You can specify default values for parameters.
function greet(name = "Guest") {
  return `Hello, ${name}!`;
}

console.log(greet()); // Output: Hello, Guest!
console.log(greet("Eve")); // Output: Hello, Eve!
//4. Returning a Value
//=>Functions can return a value using the return statement. If no return statement is used, the function returns undefined.
function multiply(a, b) {
  return a * b;
}

let product = multiply(2, 3);
console.log(product); // Output: 6
```

#### 6.What is string in Js? Explain it.

Answer:In JavaScript, strings are sequences of characters used to represent text

```javascript
// String templates
let singleQuoteString = 'Hello, world!';
let doubleQuoteString = 'Hello, world!';
let templateString = `Hello, world!`;

//=>Strigns Methods
let str = 'Hello, world!';

//1.length: Returns the length of the string.
let str = 'Hello, world!';
console.log(str.length); // Output: 13
//2.toUpperCase: Converts the string to uppercase.
let str = 'Hello, world!';
console.log(str.toUpperCase()); // Output: HELLO, WORLD!
//3.toLowerCase: Converts the string to lowercase.
let str = 'Hello, world!';
console.log(str.toLowerCase()); // Output: hello, world!

//4.slice: slice() extracts a part of a string and returns the extracted part in a new string.
//=>The method takes 2 parameters: start position, and end position (end not included).
//=>If you omit the second parameter, the method will slice out the rest of the string:
//=>If a parameter is negative, the position is counted from the end of the string:
//=>This example slices out a portion of a string from position -12 to position -6:
let text = "Apple, Banana, Kiwi";
console.log(text.slice(7,13);)//output:Banana
onsole.log(text.slice(7))//output: Banana, Kiwi
console.log(text.slice(-12))//output:Banana, Kiwi
console.log(text.slice(-12,-6))//output:Banana

//5.substring: substring() is similar to slice().
//=>The difference is that substring() cannot accept negative indexes.
let text = "Apple, Banana, Kiwi";
console.log(text.slice(7,13);)//output:Banana




//6.substr:substr() is similar to slice().
//=>The difference is that the second parameter specifies the length of the extracted part.
let str = "Apple, Banana, Kiwi";
console.log( str.substr(7, 6);) // output - Banana

//7.replace: replaces a specified value with another value in a string.
let str = "Hello World";
console.log(str.replace('world', 'everyone')); // Output: Hello, everyone!

//8.split: Splits a string into an array of substrings.
let str = "Hello World";
let words = str.split(' ');
console.log(words); // Output: ["Hello,", "world!"]

//9.charAt: Returns the character at a specified index.
let str = "Hello World";
console.log(str.charAt(1)); // Output: e


//10.trim: Removes whitespace from both sides of a string.
let strWithWhitespace = '   Hello, world!   ';
console.log(strWithWhitespace.trim()); // Output: Hello, world!

// Strings Search
//11.indexOf: Returns the index of the first occurrence of a specified value, or -1 if not found.
let str = "Hello World";
console.log(str.indexOf('world')); // Output: 7
//12.lastIndexOf: Returns the index of the last occurrence of a specified value, or -1 if not found.
let str2 = 'Hello, world! Hello, everyone!';
console.log(str2.lastIndexOf('Hello')); // Output: 13
//13.includes: Determines whether a string contains the characters of a specified string.
let str = "Hello World";
console.log(str.includes('world')); // Output: true
//14.startsWith: Determines whether a string begins with the characters of a specified string.
let str = "Hello World";
console.log(str.startsWith('Hello')); // Output: true
//15.endsWith: Determines whether a string ends with the characters of a specified string.
let str = "Hello World";
console.log(str.endsWith('!')); // Output: true
```

#### 7. What is object in Js? Explain it.

Answer:In JavaScript, an object is a collection of properties, where each property is a key-value pair. Objects are used to store data and functions, making them essential for creating complex data structures.

```javascript
//1. Object Properties

//=> Properties are values associated with an object. A property can be a primitive value, an object, or a function.
let person = {
  firstName: "John",
  lastName: "Doe",
  age: 30,
  isEmployed: true,
};
//2. Accessing Properties

// =>You can access object properties using dot notation or bracket notation.
console.log(person.firstName); // Dot notation: Output: John
console.log(person["lastName"]); // Bracket notation: Output: Doe
//3. Methods:  are functions that are properties of an object. They define behaviors for the object.
let person = {
  firstName: "John",
  lastName: "Doe",
  age: 30,
  fullName: function () {
    return this.firstName + " " + this.lastName;
  },
};

console.log(person.fullName()); // Calling method: Output: John Doe
//4. Displaying Objects
/*

Displaying the Object Properties by name
Displaying the Object Properties in a Loop
Displaying the Object using Object.values()
Displaying the Object using JSON.stringify()
*/

const person = {
  name: "John",
  age: 30,
  city: "New York",
};

//1  Display Properties by Name
document.getElementById("demo").innerHTML =
  person.name + "," + person.age + "," + person.city;

//2 Displaying Properties in a Loop

const person = {
  name: "John",
  age: 30,
  city: "New York",
};

//=> Build a Text
let text = "";
for (let x in person) {
  text += person[x] + " ";
}

//=> Display the Text
document.getElementById("demo").innerHTML = text;

//3 Using Object.values()

const person = {
  name: "John",
  age: 30,
  city: "New York",
};

//=> Create an Array
const myArray = Object.values(person);

//=> Display the Array
document.getElementById("demo").innerHTML = myArray;

//4. Using JSON.stringify()

const person = {
  name: "John",
  age: 30,
  city: "New York",
};

//=> Stringify Object
let myString = JSON.stringify(person);

//=> Display String
document.getElementById("demo").innerHTML = myString;
```

#### 8. What is array in Js? Explain it.

Answer:In JavaScript, an array is a data structure that can hold multiple values (elements) in a single variable, . Arrays can contain elements of any type, including numbers, strings, objects, and even other arrays.

```javascript
// Creating Array
// Array literals
let fruits = ['Apple', 'Banana', 'Cherry'];
let numbers = [1, 2, 3, 4, 5];

// Array constructor
let cars = new Array('Toyota', 'Honda', 'Ford');
//Acessing Array
console.log(fruits[0]); // Output: Apple
console.log(numbers[2]); // Output: 3

//Array Methodes
//=>1.length: Returns the number of elements in an array.
let fruits = ['Apple', 'Banana', 'Cherry'];
console.log(fruits.length); // Output: 3

//=>2.push: Adds one or more elements to the end of an array.
let fruits = ['Apple', 'Banana', 'Cherry'];
fruits.push('Date');
console.log(fruits); // Output: ["Apple", "Banana", "Cherry", "Date"]

//=>3.pop: Removes the last element from an array.
let fruits = ['Apple', 'Banana', 'Cherry'];
let lastFruit = fruits.pop();
console.log(lastFruit); // Output: Date
console.log(fruits); // Output: ["Apple", "Banana", "Cherry"]

//=>4.shift: Removes the first element from an array.
let fruits = ['Apple', 'Banana', 'Cherry'];
let firstFruit = fruits.shift();
console.log(firstFruit); // Output: Apple
console.log(fruits); // Output: ["Banana", "Cherry"]

//=>5.unshift: Adds one or more elements to the beginning of an array.
let fruits = ['Apple', 'Banana', 'Cherry'];
fruits.unshift('Apricot');
console.log(fruits); // Output: ["Apricot", "Banana", "Cherry"]

//=>6.indexOf: Returns the first index at which a given element can be found, or -1 if it is not present.
let fruits = ['Apple', 'Banana', 'Cherry'];
console.log(fruits.indexOf('Banana')); // Output: 1

//=>7.splice:The splice method changes the contents of an array by removing or replacing existing elements and/or adding new elements in place. This method modifies the original array and returns an array containing the deleted elements.
array.splice(start, deleteCount, item1, item2, ...)
let fruits = ['apple', 'banana', 'cherry', 'date'];
let removedFruits = fruits.splice(1, 2, 'orange', 'grape');
console.log(fruits);         // Output: ['apple', 'orange', 'grape', 'date']
console.log(removedFruits);  // Output: ['banana', 'cherry']

//=>8.slice: The slice method returns a shallow copy of a portion of an array into a new array object. It does not modify the original array
array.slice(start, end)
let fruits = ['apple', 'banana', 'cherry', 'date'];
let slicedFruits = fruits.slice(1, 3);
console.log(fruits);        // Output: ['apple', 'banana', 'cherry', 'date']
console.log(slicedFruits);  // Output: ['banana', 'cherry']

//=>9.concat: Merges two or more arrays.
let moreFruits = ['Date', 'Elderberry'];
let allFruits = fruits.concat(moreFruits);
console.log(allFruits); // Output: ["Apricot", "Blueberry", "Cranberry", "Cherry", "Date", "Elderberry"]

//=>10.join: Joins all elements of an array into a string.
let fruits=["Apricot", "Blueberry", "Cranberry", "Cherry", ]
let fruitString = fruits.join(', ');
console.log(fruitString); // Output: "Apricot, Blueberry, Cranberry, Cherry"

//=>11.reverse: Reverses the order of the elements in an array.
let fruits=["Apricot", "Blueberry", "Cranberry", "Cherry", ]
fruits.reverse();
console.log(fruits); // Output: ["Cherry", "Cranberry", "Blueberry", "Apricot"]

//=>12.sort: Sorts the elements of an array.
let fruits=["Apricot", "Blueberry", "Cranberry", "Cherry", ]
fruits.sort();
console.log(fruits); // Output: ["Apricot", "Blueberry", "Cherry", "Cranberry"]

//=>13.forEach: Executes a provided function once for each array element.
fruits.forEach(function (fruit) {
console.log(fruit);
});
// Output:
// Apricot
// Blueberry
// Cherry
// Cranberry

//=>14.map: Creates a new array with the results of calling a provided function on every element in the array.
let fruits=["Apricot", "Blueberry", "Cranberry", "Cherry", ]
let fruitLengths = fruits.map(function (fruit) {
return fruit.length;
});
console.log(fruitLengths); // Output: [7, 9, 6, 9]

//=>15.filter: Creates a new array with all elements that pass the test implemented by the provided function.
let fruits=["Apricot", "Blueberry", "Cranberry", "Cherry", ]
let longFruits = fruits.filter(function (fruit) {
return fruit.length > 6;
});
console.log(longFruits); // Output: ["Apricot", "Blueberry", "Cranberry"]

//=>16.reduce: Executes a reducer function on each element of the array, resulting in a single output value.
array.reduce(callback, initialValue)
//example-1.
const numbers = [1, 2, 3, 4, 5];
const sum = numbers.reduce((accumulator, currentValue) => {
return accumulator + currentValue;
}, 0);

console.log(sum);  // Output: 15
/*
accumulator starts at 0 (the initialValue).
Each currentValue (each element in the numbers array) is added to the accumulator.
The final accumulated value is 15.*/
//example-2.
const arrays = [[1, 2], [3, 4], [5, 6]];

const flattened = arrays.reduce((accumulator, currentValue) => {
return accumulator.concat(currentValue);
}, []);

console.log(flattened);  // Output: [1, 2, 3, 4, 5, 6]
/*
In this example:

accumulator starts as an empty array [].
Each currentValue (each sub-array in the arrays array) is concatenated to the accumulator.
The final accumulated value is a single flattened array [1, 2, 3, 4, 5, 6].*/

//example-3
const fruits = ['apple', 'banana', 'orange', 'apple', 'orange', 'banana', 'apple'];

const fruitCount = fruits.reduce((accumulator, currentValue) => {
if (accumulator[currentValue]) {
accumulator[currentValue]++;
} else {
accumulator[currentValue] = 1;
}
return accumulator;
}, {});

console.log(fruitCount);  // Output: { apple: 3, banana: 2, orange: 2 }

/*
In this example:

accumulator starts as an empty object {}.
For each currentValue (each fruit in the fruits array), it increments the count of that fruit in the accumulator.
The final accumulated value is an object { apple: 3, ban */

//example-4
const people = [
{ name: 'Alice', age: 21 },
{ name: 'Bob', age: 21 },
{ name: 'Charlie', age: 25 }
];

const groupedByAge = people.reduce((accumulator, currentValue) => {
const age = currentValue.age;
if (!accumulator[age]) {
accumulator[age] = [];
}
accumulator[age].push(currentValue);
return accumulator;
}, {});

console.log(groupedByAge);
// Output:
// {
//   21: [
//     { name: 'Alice', age: 21 },
//     { name: 'Bob', age: 21 }
//   ],
//   25: [{ name: 'Charlie', age: 25 }]
// }


/*
In this example:
accumulator starts as an empty object {}.
For each currentValue (each person object in the people array), it groups people by their age in the accumulator.
The final accumulated value is an object grouping people by their age.*/
// => Array Search
//=>17.find: Returns the value of the first element that satisfies the provided testing function.
let fruits=["Apricot", "Blueberry", "Cranberry", "Cherry", ]
let foundFruit = fruits.find(function (fruit) {
return fruit.startsWith('C');
});
console.log(foundFruit); // Output: Cranberry

//=>18.findIndex: Returns the index of the first element that satisfies the provided testing function.
let fruits=["Apricot", "Blueberry", "Cranberry", "Cherry", ]
let foundIndex = fruits.findIndex(function (fruit) {
return fruit.startsWith('C');
});
console.log(foundIndex); // Output: 2

//=>19.every: Tests whether all elements in the array pass the test implemented by the provided function.
let fruits=["Apricot", "Blueberry", "Cranberry", "Cherry", ]
let allLong = fruits.every(function (fruit) {
return fruit.length > 5;
});
console.log(allLong); // Output: true

//=>20.some: Tests whether at least one element in the array passes the test implemented by the provided function.
let fruits=["Apricot", "Blueberry", "Cranberry", "Cherry", ]
let someLong = fruits.some(function (fruit) {
return fruit.length > 8;
});
console.log(someLong); // Output: true

//=>21.The Array.from() method creates a new, shallow-copied array instance from an array-like or iterable object.
// Creating an array from a string
let str = 'hello';
let arr = Array.from(str);
console.log(arr); // Output: ["h", "e", "l", "l", "o"]

//22 Creating an array from a Set
let set = new Set(['a', 'b', 'c']);
let arrFromSet = Array.from(set);
console.log(arrFromSet); // Output: ["a", "b", "c"]

//23 Creating an array from a NodeList
let nodeList = document.querySelectorAll('p');
let arrFromNodeList = Array.from(nodeList);
console.log(arrFromNodeList); // Output: NodeList elements converted to array

//=>24.The keys() method returns a new Array Iterator object that contains the keys for each index in the array.
let fruits = ['Apple', 'Banana', 'Cherry'];
let keys = fruits.keys();

for (let key of keys) {
console.log(key);
}
// Output:
// 0
// 1
// 2


```

#### 9. What is conditional statement in Js? Explain it.

Answer:Conditional statements are used to perform different actions based on different conditions.

```javascript
//=>if Statement:The if statement is used to specify a block of code to be executed if a specified condition is true.
if (condition) {
  // code to be executed if condition is true
}
//Example
let age = 18;

if (age >= 18) {
  console.log("You are an adult.");
}
// Output: You are an adult.

//=>else Statement:The else statement specifies a block of code to be executed if the condition in the if statement is false.
if (condition) {
  // code to be executed if condition is true
} else {
  // code to be executed if condition is false
}

//Example
let age = 16;

if (age >= 18) {
  console.log("You are an adult.");
} else {
  console.log("You are a minor.");
}
// Output: You are a minor.

//=>else if Statement:The else if statement specifies a new condition to test if the first condition is false.
if (condition1) {
  // code to be executed if condition1 is true
} else if (condition2) {
  // code to be executed if condition1 is false and condition2 is true
} else {
  // code to be executed if both condition1 and condition2 are false
}

//Example
let score = 85;

if (score >= 90) {
  console.log("Grade: A");
} else if (score >= 80) {
  console.log("Grade: B");
} else if (score >= 70) {
  console.log("Grade: C");
} else if (score >= 60) {
  console.log("Grade: D");
} else {
  console.log("Grade: F");
}
// Output: Grade: B

//=>Example: Comprehensive Usage of if, else if, and else
let weather = "sunny";

if (weather === "rainy") {
  console.log("Take an umbrella.");
} else if (weather === "sunny") {
  console.log("Wear sunglasses.");
} else if (weather === "snowy") {
  console.log("Wear a coat.");
} else {
  console.log("Have a nice day!");
}
// Output: Wear sunglasses.

let time = 14;

if (time < 12) {
  console.log("Good morning!");
} else if (time < 18) {
  console.log("Good afternoon!");
} else {
  console.log("Good evening!");
}
// Output: Good afternoon!

//  Switch Statement: The switch statement is used to perform different actions based on different conditions. It is often used when testing multiple conditions.
switch (expression) {
  case value1:
    // code to be executed if expression === value1
    break;
  case value2:
    // code to be executed if expression === value2
    break;
  default:
  // code to be executed if expression doesn't match any case
}

//Example
let day = "Monday";

switch (day) {
  case "Monday":
    console.log("Start of the work week.");
    break;
  case "Wednesday":
    console.log("Midweek day.");
    break;
  case "Friday":
    console.log("End of the work week.");
    break;
  default:
    console.log("It's a regular day.");
}
// Output: Start of the work week.
```

#### 10. What is loop in Js? Explain it.

Answer:Loops are used to execute a block of code repeatedly.

```javascript
// Syntax
//a.for loop
for (initialization; condition; increment) {
  // code to be executed
}

//b.while loop
while (condition) {
  // code to be executed
}

//c. do while loop
do {
  // code to be executed
} while (condition);

//d.for in loop
for (variable in object) {
  // code to be executed
}

//e.for of loop
for (variable of iterable) {
  // code to be executed
}
// Comphrensive Usage
// for loop
for (let i = 0; i < 5; i++) {
  console.log("for loop:", i);
}

// while loop
let j = 0;
while (j < 5) {
  console.log("while loop:", j);
  j++;
}

// do...while loop
let k = 0;
do {
  console.log("do...while loop:", k);
  k++;
} while (k < 5);

// for...in loop (Object)
let car = { make: "Toyota", model: "Camry", year: 2021 };
for (let key in car) {
  console.log("for...in loop (Object):", key, car[key]);
}

// for...in loop (Array)
let colors = ["Red", "Green", "Blue"];
for (let index in colors) {
  console.log("for...in loop (Array):", index, colors[index]);
}

// for...of loop (Array)
for (let color of colors) {
  console.log("for...of loop (Array):", color);
}

// for...of loop (String)
let greeting = "Hello";
for (let char of greeting) {
  console.log("for...of loop (String):", char);
}
```

#### 11 What is an IIFE in Js? Explain it.

An Immediately Invoked Function Expression in JavaScript is a function that is immediately executed after it is defined.

```javascript
(function () {
  console.log("This function runs immediately!");
})();
//Example-2
(function (name) {
  console.log("Hello, " + name + "!");
})("Alice");
//Example-3
var result = (function () {
  var privateVariable = "I'm private!";
  return privateVariable;
})();

console.log(result); // Outputs: "I'm private!"
// console.log(privateVariable); // Error: privateVariable is not defined
```

#### 12. What are the number methodes in Js? Explain it.

Answer:In JavaScript, numbers are a primitive data type used to represent both integers and floating-point values

```javascript
// Numbers can be created directly as literals, or using the Number constructor.
let num1 = 42; // Literal
let num2 = 3.14; // Literal
let num3 = new Number(123); // Using constructor
// 1. Number Methods
//=>toString: Converts a number to a string.
let num = 123;
console.log(num.toString()); // Output: "123"

//=> toFixed: Formats a number using fixed-point notation.
let num = 3.14159;
console.log(num.toFixed(2)); // Output: "3.14"

//=>toPrecision: Formats a number to a specified length.
let num = 3.14159;
console.log(num.toPrecision(3)); // Output: "3.14"

//

//2. Number Function

//=>parseInt: Parses a string and returns an integer.
let str = "123";
console.log(parseInt(str)); // Output: 123

//=> parseFloat: Parses a string and returns a floating-point number.
let str = "3.14";
console.log(parseFloat(str)); // Output: 3.14

//=>isNaN: Determines whether a value is NaN.
let value = "abc";
console.log(isNaN(value)); // Output: true

//3.Math Object
//=>Math.PI: The ratio of the circumference of a circle to its diameter (approximately 3.14159).
console.log(Math.PI); // Output: 3.141592653589793
//=>Math.abs: Returns the absolute value of a number.
console.log(Math.abs(-7.25)); // Output: 7.25
//=>Math.ceil: Rounds a number up to the next largest integer.
console.log(Math.ceil(4.1)); // Output: 5

//=>Math.floor: Rounds a number down to the next smallest integer.
console.log(Math.floor(4.9)); // Output: 4

//=>Math.round: Rounds a number to the nearest integer.
console.log(Math.round(4.5)); // Output: 5

//=>Math.max: Returns the largest of zero or more numbers.
console.log(Math.max(1, 3, 2)); // Output: 3

//=>Math.min: Returns the smallest of zero or more numbers.
console.log(Math.min(1, 3, 2)); // Output: 1

//=>Math.random: Returns a pseudo-random number between 0 (inclusive) and 1 (exclusive).
console.log(Math.random()); // Output: a random number between 0 and 1

//=>Math.sqrt: Returns the square root of a number.
console.log(Math.sqrt(16)); // Output: 4

//=>Math.pow: Returns the base to the exponent power, that is, base^exponent.
console.log(Math.pow(2, 3)); // Output: 8

//4.Number Properties
//=>  Number.MAX_VALUE: The maximum representable number.
console.log(Number.MAX_VALUE); // Output: 1.7976931348623157e+308

//=>Number.MIN_VALUE: The minimum representable number.
console.log(Number.MIN_VALUE); // Output: 5e-324

//=>  Number.NaN: Represents "Not-a-Number".
console.log(Number.NaN); // Output: NaN
```

#### 13. Explain the date methodes.

```javascript
const now = new Date();

console.log("Current Date and Time:", now);

// Getting components
console.log("Year:", now.getFullYear());
console.log("Month:", now.getMonth() + 1); // Add 1 since months are 0-indexed
console.log("Date:", now.getDate());
console.log("Day:", now.getDay());
console.log("Hours:", now.getHours());
console.log("Minutes:", now.getMinutes());
console.log("Seconds:", now.getSeconds());
console.log("Milliseconds:", now.getMilliseconds());

// Setting components
now.setFullYear(2025);
now.setMonth(11); // December
now.setDate(25);
now.setHours(15);
now.setMinutes(30);
now.setSeconds(45);
now.setMilliseconds(500);
console.log("Updated Date and Time:", now);

// Formatting date
console.log("Date to String:", now.toString());
console.log("Date to ISO String:", now.toISOString());
console.log("Date to Locale String:", now.toLocaleString());
```

#### 14.What is arrow fucntion in Js? Explain it.

Answer:Arrow functions are a concise way to write anonymous function expressions in JavaScript.

```javascript
//Basic syntax
// Traditional function expression
const add = function (a, b) {
  return a + b;
};

// Arrow function expression
const add = (a, b) => {
  return a + b;
};

// Arrow function with implicit return (when the function body has a single expression)
const add = (a, b) => a + b;
//1.Basic Arrow Function
// Traditional function
const multiply = function (x, y) {
  return x * y;
};

// Arrow function
const multiply = (x, y) => x * y;

console.log(multiply(2, 3)); // Output: 6
//2. Arrow Function with No Parameters
// Traditional function
const greet = function () {
  return "Hello, world!";
};

// Arrow function
const greet = () => "Hello, world!";

console.log(greet()); // Output: Hello, world!
//3.Arrow Function with a Single Parameter
// Traditional function
const square = function (n) {
  return n * n;
};

// Arrow function
const square = (n) => n * n;

console.log(square(4)); // Output: 16
//4.Lexical this Binding
// Example showing lexical this
function Person() {
  this.age = 0;

  setInterval(() => {
    this.age++; // `this` refers to the Person object
    console.log(this.age);
  }, 1000);
}

const person = new Person();
// This will log incrementing values of age every second
// .5No arguments Object
// Example with traditional function and arguments object
function traditionalFunction() {
  console.log(arguments);
}

traditionalFunction(1, 2, 3); // Output: [1, 2, 3]

// Example with arrow function and rest parameters
const arrowFunction = (...args) => {
  console.log(args);
};

arrowFunction(1, 2, 3); // Output: [1, 2, 3]

//Arrow Function  with Array Methodes
const numbers = [1, 2, 3, 4, 5];
const squares = numbers.map((n) => n * n);
console.log(squares); // Output: [1, 4, 9, 16, 25]
//Event Handeling
document.getElementById("myButton").addEventListener("click", () => {
  console.log("Button clicked!");
});
//No arguments objects:
const logArguments = (...args) => {
  console.log(args);
};
logArguments(1, 2, 3); // Output: [1, 2, 3]
```

#### 16. What is spread operator? Explain it

```javascript
//The spread operator in JavaScript, represented by three dots (...) & expands arrays, objects, or strings into individual elements. It's useful for copying and merging:

//Expanding Arrays
//The spread operator can be used to unpack elements of an array.
const numbers = [1, 2, 3];
const newNumbers = [...numbers, 4, 5, 6];

console.log(newNumbers); // Output: [1, 2, 3, 4, 5, 6]
//In this example, the numbers array is expanded, and additional elements 4, 5, and 6 are added to the newNumbers array.

//Combining Arrays
//The spread operator can combine multiple arrays into one.
const array1 = [1, 2, 3];
const array2 = [4, 5, 6];
const combinedArray = [...array1, ...array2];
console.log(combinedArray); // Output: [1, 2, 3, 4, 5, 6]
//Here, array1 and array2 are combined into a single array combinedArray.

//Copying Arrays
//The spread operator can create a shallow copy of an array.
const originalArray = [1, 2, 3];
const copiedArray = [...originalArray];

console.log(copiedArray); // Output: [1, 2, 3]

//Expanding Function Arguments
//The spread operator can expand an array of arguments in function calls.
function sum(a, b, c) {
  return a + b + c;
}
//
const numbers = [1, 2, 3];
console.log(sum(...numbers)); // Output: 6
//Here, the numbers array is expanded into individual arguments for the sum function.

// Combining objects
const obj1 = { a: 1, b: 2 };
const obj2 = { c: 3, d: 4 };
const combinedObj = { ...obj1, ...obj2 };
console.log(combinedObj); // Output: { a: 1, b: 2, c: 3, d: 4 }

// Copying an object
const copiedObj = { ...obj1 };
console.log(copiedObj); // Output: { a: 1, b: 2 }
```

#### 17. What is rest operator? Explain it

```javascript
//....................................Rest Operator.............................//

// The rest operator in JavaScript, represented by three dots (...), &  allows a function to accept an indefinite number of arguments as an array and destructuring assignments.
function functionName(...restParameter) {
  // Function body
}
//...restParameter: The rest parameter syntax is used to represent an indefinite number of arguments as an array.
// Function to calculate the sum of multiple numbers
function sum(...numbers) {
  let total = 0;
  for (let num of numbers) {
    total += num;
  }
  return total;
}

console.log(sum(1, 2, 3)); // Output: 6
console.log(sum(1, 2, 3, 4, 5)); // Output: 15
console.log(sum(10, 20)); // Output: 30
/*In this example:

The sum function uses the rest parameter ...numbers to collect all passed arguments into an array called numbers.
Inside the function, the numbers array is iterated over using a for...of loop to calculate the total sum of all numbers.
The function returns the total sum of the numbers.*/
// Function to concatenate multiple strings
function concatenate(separator, ...strings) {
  return strings.join(separator);
}

console.log(concatenate(", ", "apple", "banana", "orange")); // Output: 'apple, banana, orange'
console.log(concatenate(" - ", "JavaScript", "is", "awesome")); // Output: 'JavaScript - is - awesome'
/*
The concatenate function takes a separator as the first argument and collects the rest of the arguments into an array called strings using the rest parameter ...strings.
Inside the function, the join method is used to concatenate the strings in the strings array with the specified separator.
The function returns the concatenated string.*/
```

#### 18. What is ternary operator? Explain it

```javascript
//...................................Ternery Operator...........................................//

//The ternary operator in JavaScript is a concise way to perform conditional operations.
//- condition ? expressionIfTrue : expressionIfFalse

// condition ? expressionIfTrue : expressionIfFalse
const age = 18;
const canVote = age >= 18 ? "Yes, you can vote." : "No, you cannot vote.";

console.log(canVote); // Output: Yes, you can vote.
//Nested
const score = 85;
const grade = score >= 90 ? "A" : score >= 80 ? "B" : score >= 70 ? "C" : "F";

console.log(grade); // Output: B
//Using Ternary Operator for Function Return
function getDiscount(price) {
  return price > 100 ? 10 : 5;
}

console.log(getDiscount(150)); // Output: 10
console.log(getDiscount(50)); // Output: 5
//Ternary Operator for JSX in React
const isLoggedIn = true;

const greeting = isLoggedIn ? <h1>Welcome back!</h1> : <h1>Please sign in.</h1>;

ReactDOM.render(greeting, document.getElementById("root"));
```

#### 19 What is Destructuring?

Destructuring is a convenient way to extract values from arrays or properties from objects and assign them to variables.

```javascript
//Basic Array Destructuring
const numbers = [1, 2, 3];

// Destructuring assignment
const [a, b, c] = numbers;

console.log(a); // Output: 1
console.log(b); // Output: 2
console.log(c); // Output: 3

/*In this example:

We have an array numbers containing three elements.
We use arr */
```

```javascript
//Skipping Elements
const numbers = [1, 2, 3, 4, 5];

// Skipping elements
const [first, , third] = numbers;

console.log(first); // Output: 1
console.log(third); // Output: 3

//Here, we're skipping the second element of the array during destructuring.
```

```javascript
//Rest Syntax
const numbers = [1, 2, 3, 4, 5];

// Using rest syntax to collect remaining elements
const [first, ...rest] = numbers;

console.log(first); // Output: 1
console.log(rest); // Output: [2, 3, 4, 5]

//The rest syntax (...rest) collects the remaining elements of the array after the destructured elements.
```

```javascript
//Basic Object Destructuring
const person = {
  name: "John",
  age: 30,
};

// Destructuring assignment
const { name, age } = person;

console.log(name); // Output: John
console.log(age); // Output: 30

//In this example, we're extracting the name and age properties from the person object into variables of the same name.
```

```javascript
//Renaming Variables
const person = {
  firstName: "John",
  lastName: "Doe",
};

// Renaming variables during destructuring
const { firstName: fName, lastName: lName } = person;

console.log(fName); // Output: John
console.log(lName); // Output: Doe

//Here, we're assigning new variable names (fName and lName) during object destructuring.
```

```javascript
//Default Values
const person = {
  firstName: "John",
};

// Using default values during destructuring
const { firstName, lastName = "Doe" } = person;

console.log(firstName); // Output: John
console.log(lastName); // Output: Doe (default value)

//In this example, we're providing a default value for the lastName property during destructuring.ss
```

```javascript

```

#### 20.What is Scope in Js? Explain it.

Scope is the accessibility of variables, functions, and objects in some particular part of your code during runtime.

```javascript
//Global
var globalVariable = "I am global";

function myFunction() {
  console.log(globalVariable); // Accessible
}
// Local
function myFunction() {
  var localVar = "I am local";
  console.log(localVar); // Accessible
}

console.log(localVar); // Not accessible - will throw a ReferenceError
// Block
{
  let blockScopedVar = "I am block scoped";
  console.log(blockScopedVar); // Accessible
}

console.log(blockScopedVar); // Not accessible - will throw a ReferenceError
```

#### 21.What is Hoisting in Js? Explain it.

Hoisting is JavaScript's behavior of moving variable and function declarations to the top of their containing scope during compilation.

```JavaScript
// Example 1: Variable Hoisting
console.log(x); // Output: undefined
var x = 5;

// Example 2: Function Hoisting
sayHello(); // Output: "Hello!"

function sayHello() {
console.log("Hello!");
}
```

In Example 2, sayHello() is called before its declaration, but it still works because the function declaration function sayHello() {...} is hoisted to the top of its containing scope.

#### 22 What is "use strict" in Js? Explain it

The "use strict" directive enables strict mode in JavaScript, which enforces stricter rules and provides better error handling in the code.

```javascript
//Enabling Strict Mode in an Entire Script
"use strict";

function myFunction() {
  let x = 3.14; // This will work
  // y = 3.14; // This would throw an error (y is not defined)
}

myFunction();
//In the above example, if you uncomment the line y = 3.14;, it will throw a ReferenceError because y is not declared.
```

```javascript
//Enabling Strict Mode in a Function
function myStrictFunction() {
  "use strict";
  let x = 3.14; // This will work
  // y = 3.14; // This would throw an error (y is not defined)
}

function myNonStrictFunction() {
  y = 3.14; // This will work (y is implicitly declared in the global scope)
}

myStrictFunction();
myNonStrictFunction();
```

```javascript
//1. Assignment to Undeclared Variables
"use strict";
x = 3.14; // Throws ReferenceError: x is not defined
//2. Assignment to Read-Only Properties
("use strict");
const obj = {};
Object.defineProperty(obj, "x", { value: 42, writable: false });
obj.x = 9; // Throws TypeError: Cannot assign to read only property 'x' of object

//3.Using delete on Variables or Functions
("use strict");
let x = 3.14;
delete x; // Throws SyntaxError: Delete of an unqualified identifier in strict mode.
//4.Duplicate parameters
("use strict");
function sum(a, a, c) {
  // Throws SyntaxError: Duplicate parameter name not allowed in this context
  return a + a + c;
}
//5."use strict";
let num = 010; // Throws SyntaxError: Octal literals are not allowed in strict mode.
```

#### 23.What is 'this' key word in Js?Explain it

Ans:- In JavaScript, the keyword this is a reference to the context in which a function is called.

<b> 1 .Implicit Binding</b>
Implicit binding occurs when you call a function as a method of an object. The this keyword inside the function refers to the object preceding the dot.

```javascript
const person = {
  name: "Alice",
  greet: function () {
    console.log(`Hello, my name is ${this.name}`);
  },
};

person.greet(); // Output: Hello, my name is Alice
//Here, this.name refers to person.name because greet is called on the person object.
```

<b> 2 Explicit Binding</b>

Explicit binding occurs when you use call, apply, or bind to set this explicitly.

```javascript
// .call
function greet() {
  console.log(`Hello, my name is ${this.name}`);
}

const person = { name: "Bob" };

greet.call(person); // "Hello, my name is Bob"

//Here, call explicitly sets this to person.

//.apply
function greet(greeting) {
  console.log(`${greeting}, my name is ${this.name}`);
}

const person = { name: "Charlie" };

greet.apply(person, ["Hi"]); // "Hi, my name is Charlie"

// .bind
function greet() {
  console.log(`Hello, my name is ${this.name}`);
}

const person = { name: "David" };

const boundGreet = greet.bind(person);
boundGreet(); // "Hello, my name is David"

//bind returns a new function with this bound to person.
```

<b>3.New Binding</b>

When a function is used as a constructor with the new keyword, this refers to the newly created object.

```javascript
function Person(name) {
  this.name = name;
}

const e = new Person("Eve");
console.log(e.name); // "Eve"
```

<b>4. Default Binding</b>

If none of the above rules apply, this defaults to the global object (in browsers, this is the window object). In strict mode, this will be undefined.

```javascript
function greet() {
  console.log(this);
}

greet(); // In non-strict mode: Window object (or global object in Node.js)
// In strict mode: undefined
```

Summary

- Implicit Binding: this refers to the object before the dot.
- Explicit Binding: Using .call, .apply, or .bind to set this.
- New Binding: this refers to the new object created by the constructor.
- Default Binding: Global object (window in browsers) or undefined in strict mode.

Understanding how this is determined by different binding rules can help you avoid common pitfalls and write more predictable and maintainable code.

#### 24 What is constructor? Explain it.

Ans:Constructor is a function used to create multiple objects of the same type.

```javascript
function Person(firstName, lastName, age) {
  this.firstName = firstName;
  this.lastName = lastName;
  this.age = age;

  this.fullName = function () {
    return this.firstName + " " + this.lastName;
  };
}

let person1 = new Person("Alice", "Smith", 25);
let person2 = new Person("Bob", "Brown", 28);

console.log(person1.fullName()); // Output: Alice Smith
console.log(person2.fullName()); // Output: Bob Brown
```

#### 25.What is event in Js? Explain it.

Answer:Events are actions or occurrences that happen in the browser, and they can be handled using JavaScript.

```javascript
//Common event types include:
/*
=>Mouse Events: click, dblclick, mouseover, mouseout, mousemove
=>Keyboard Events: keydown, keyup, keypress
=>Form Events: submit, change, focus, blur
=>Window Events: load, resize, scroll, unload
*/



//Adding Event Listeners
//=> Using addEventListener: Syntax:-
element.addEventListener(event, function, useCapture);

/*
=>element: The HTML element you want to add the event listener to.
=>event: The name of the event (e.g., "click", "mouseover").
=>function: The function to run when the event occurs.
=>useCapture: Optional boolean to specify the event flow.
*/

//=>Example:
<!DOCTYPE html>
<html>
<head>
<title>Event Listener Example</title>
</head>
<body>
<button id="myButton">Click me</button>
<p id="myText">Hello!</p>

<script>
// Get references to the elements
let button = document.getElementById("myButton");
let text = document.getElementById("myText");

// Add event listener to the button
button.addEventListener("click", function() {
text.innerHTML = "Button clicked!";
});
</script>
</body>
</html>
//Using Event Handler Propertise:You can also set event handlers directly using properties like onclick, onmouseover, etc.
//=> Example
<!DOCTYPE html>
<html>
<head>
<title>Event Handler Properties Example</title>
</head>
<body>
<button id="myButton">Click me</button>
<p id="myText">Hello!</p>

<script>
// Get references to the elements
let button = document.getElementById("myButton");
let text = document.getElementById("myText");

// Set event handler property
button.onclick = function() {
text.innerHTML = "Button clicked!";
};
</script>
</body>
</html>
// Event Object:When an event occurs, an event object is created and passed to the event handler. This object contains useful information about the event, such as the type of event, the element that triggered the event, and more.

// => Example
<!DOCTYPE html>
<html>
<head>
<title>Event Object Example</title>
</head>
<body>
<button id="myButton">Click me</button>
<p id="myText">Hello!</p>

<script>
// Get references to the elements
let button = document.getElementById("myButton");
let text = document.getElementById("myText");

// Add event listener to the button
button.addEventListener("click", function(event) {
text.innerHTML = "Button clicked at position (" + event.clientX + ", " + event.clientY + ")";
});
</script>
</body>
</html>



```

```html
//Comphresnsive usage:
<!DOCTYPE html>
<html>
  <head>
    <title>Form Validation</title>
  </head>
  <body>
    <form id="myForm">
      <label for="username">Username:</label>
      <input type="text" id="username" name="username" />
      <input type="submit" value="Submit" />
    </form>

    <script>
      document
        .getElementById("myForm")
        .addEventListener("submit", function (event) {
          let username = document.getElementById("username").value;
          if (username === "") {
            alert("Username cannot be empty!");
            event.preventDefault(); // Prevent form submission
          } else {
            alert("Form submitted successfully!");
          }
        });
    </script>
  </body>
</html>
```

#### 26 What is DOM ? Explain it.

Answer:The Document Object Model (DOM) is a programming interface that allows javascript to update the content, structure, and style of web documents dynamically.

```javascript
// Acessing DOM elements
//=>getElementById:
const element = document.getElementById("myId");

//=>getElementsByClassName:
const elements = document.getElementsByClassName("myClass");

//=>getElementsByTagName
const elements = document.getElementsByTagName("div");

//=>querySelector:
const element = document.querySelector(".myClass");

//=>querySelectorAll:
const elements = document.querySelectorAll(".myClass");

//Modifying DOM elements

//=>Changing Content:
const element = document.getElementById("myId");
element.innerHTML = "New Content";

//=>Changing Style:
const element = document.getElementById("myId");
element.style.color = "red";

//=>Changing Attributes
const element = document.getElementById("myId");
element.setAttribute("class", "newClass");

//=>Adding and Removing Classes:
const element = document.getElementById("myId");
element.classList.add("newClass");
element.classList.remove("oldClass");

//Creating and Removing Elements

//=>Creating Elements
const newElement = document.createElement("div");
newElement.innerHTML = "New Element";
document.body.appendChild(newElement);

//=>Removing Elements:
const element = document.getElementById("myId");
element.remove();

//Event Handeling

//=>Adding Event Listeners:
const button = document.getElementById("myButton");
button.addEventListener("click", () => {
alert("Button clicked!");
});

//=>Removing Event Listeners:
const button = document.getElementById("myButton");
const clickHandler = () => {
alert("Button clicked!");
};

button.addEventListener("click", clickHandler);

// Remove the event listener
button.removeEventListener("click", clickHandler);

//Comphrensive Usage:
<!DOCTYPE html>
<html>
<head>
<title>DOM Manipulation Example</title>
<style>
.highlight {
color: red;
font-weight: bold;
}
</style>
</head>
<body>
<h1 id="title">Original Title</h1>
<button id="changeTitleButton">Change Title</button>
<div id="content">
<p class="text">This is a paragraph.</p>
</div>
<button id="addParagraphButton">Add Paragraph</button>
<button id="removeParagraphButton">Remove Paragraph</button>

<script>
// Change title on button click
const changeTitleButton = document.getElementById("changeTitleButton");
changeTitleButton.addEventListener("click", () => {
const title = document.getElementById("title");
title.innerHTML = "New Title";
title.classList.add("highlight");
});

// Add a new paragraph on button click
const addParagraphButton = document.getElementById("addParagraphButton");
addParagraphButton.addEventListener("click", () => {
const newParagraph = document.createElement("p");
newParagraph.innerHTML = "This is a new paragraph.";
document.getElementById("content").appendChild(newParagraph);
});

// Remove the last paragraph on button click
const removeParagraphButton = document.getElementById("removeParagraphButton");
removeParagraphButton.addEventListener("click", () => {
const content = document.getElementById("content");
const paragraphs = content.getElementsByTagName("p");
if (paragraphs.length > 0) {
content.removeChild(paragraphs[paragraphs.length - 1]);
}
});
</script>
</body>
</html>


```

#### 27 What is BOM ? Explain it.

Answer:The Browser Object Model (BOM) provides interaction with the browser itself, not just the document. It includes objects like window, navigator, screen, history, and location.

```javascript
//Key BOM objects
//a=>window:The window object represents the browser window and is the global object in a browser environment.

//=> Properties and Methodes:
/*
=>window.innerWidth and window.innerHeight: Dimensions of the window's content area.
=>window.open(): Opens a new browser window.
=>window.close(): Closes the current window.
=>window.alert(), window.confirm(), and window.prompt(): Display dialog boxes.
*/
console.log(window.innerWidth); // Logs the inner width of the window
window.alert('Hello, World!'); // Displays an alert dialog

//b=>navigator Object:The navigator object provides information about the browser.
//=>Properties:
/*
=>navigator.userAgent: User agent string for the browser.
=>navigator.platform: Platform on which the browser is running.
=>navigator.language: Language of the browser.
*/
console.log(navigator.userAgent); // Logs the user agent string
console.log(navigator.platform); // Logs the platform
console.log(navigator.language); // Logs the browser's language

//screen Object:  The screen object contains information about the user's screen.
//=> Propertise:
/*
=>screen.width and screen.height: Screen dimensions.
=>screen.availWidth and screen.availHeight: Available screen dimensions excluding taskbars.
*/
console.log(screen.width); // Logs the screen width
console.log(screen.height); // Logs the screen height

//history Object:The history object provides access to the browser's session history.
//Methods:
/*
=>history.back(): Navigates to the previous page.
=>history.forward(): Navigates to the next page.
=>history.go(n): Navigates to a specific page in the session histor
* /
//location Object:The location object contains information about the current URL and allows you to redirect the browser to a new URL.
//Propertise and Methodes:
/*
=>location.href: Full URL of the current page.
=>location.protocol: Protocol of the current URL (e.g., http:, https:).
=>location.host: Hostname and port of the URL.
=>location.pathname: Path of the URL.
=>location.search: Query string of the URL.
=>location.hash: Fragment identifier of the URL.
=>location.assign(url): Loads a new document.
=>location.reload(): Reloads the current page.*/
console.log(location.href); // Logs the full URL
location.href = "https://www.example.com"; // Redirects to a new URL
location.reload(); // Reloads the current page

//Comprehensive Example:
<!DOCTYPE html>
<html>
<head>
<title>BOM Example</title>
</head>
<body>
<button id="showInfoButton">Show Browser Info</button>
<button id="navigateButton">Navigate</button>
<button id="reloadButton">Reload</button>

<script>
document.getElementById("showInfoButton").addEventListener("click", () => {
alert(
"Browser Info:\n" +
"User Agent: " + navigator.userAgent + "\n" +
"Platform: " + navigator.platform + "\n" +
"Language: " + navigator.language + "\n" +
"Screen Width: " + screen.width + "\n" +
"Screen Height: " + screen.height
);
});

document.getElementById("navigateButton").addEventListener("click", () => {
location.href = "https://www.example.com";
});

document.getElementById("reloadButton").addEventListener("click", () => {
location.reload();
});
</script>
</body>
</html>

//=>
//=>
```

#### 28. What is JSON? Explain it.

Ans: JSON is a lightweight data interchange format that is easy for humans to read and write and easy for machines to parse and generate.

###### JSON Syntax

- Data is represented as key/value pairs.
- Keys are strings.
- Values can be strings, numbers, objects, arrays, true, false, or null.

```javascript
//Example:
{
"name": "John Doe",
"age": 30,
"isStudent": false,
"courses": ["Math", "Science", "History"],
"address": {
"street": "123 Main St",
"city": "Anytown"
}
}
//Parsing JSON in JavaScript:To convert a JSON string into a JavaScript object, use JSON.parse().
const jsonString = '{"name": "John Doe", "age": 30, "isStudent": false}';
const jsonObj = JSON.parse(jsonString);

console.log(jsonObj.name); // Output: John Doe
console.log(jsonObj.age); // Output: 30
//Converting JavaScript Object to JSON:To convert a JavaScript object into a JSON string, use JSON.stringify().
const person = {
name: "John Doe",
age: 30,
isStudent: false
};

const jsonString = JSON.stringify(person);

console.log(jsonString); // Output: {"name":"John Doe","age":30,"isStudent":false}

//Working with JSON in JavaScript: Comprehensive Example:

//a=>Parsing JSON Data from a Server
{
"users": [
{"name": "John Doe", "age": 30},
{"name": "Jane Doe", "age": 25}
]
}
//JavaScript Code to Parse the JSON:
const jsonData = '{"users":[{"name":"John Doe","age":30},{"name":"Jane Doe","age":25}]}';
const obj = JSON.parse(jsonData);

obj.users.forEach(user => {
console.log(`Name: ${user.name}, Age: ${user.age}`);
});
//b=>Sending JSON Data to a Server:
const dataToSend = {
name: "John Doe",
age: 30
};

const jsonString = JSON.stringify(dataToSend);

fetch('https://example.com/api/users', {
method: 'POST',
headers: {
'Content-Type': 'application/json'
},
body: jsonString
})
.then(response => response.json())
.then(data => console.log(data))
.catch(error => console.error('Error:', error));

```

###### Summary

- JSON (JavaScript Object Notation) is a lightweight data interchange format.
- Parsing JSON: Use JSON.parse() to convert JSON strings into JavaScript objects.

- Stringifying Objects: Use JSON.stringify() to convert JavaScript objects into JSON strings.
- Common Use Cases: Transmitting data between a server and a client, configuration files, data storage.

#### 29 What is localstorage ? Explain it

localStorage is a web storage mechanism that allows developers to store key-value pairs locally within the user's web browser.

```javascript
// Storing data in localStorage
localStorage.setItem("username", "john_doe");
localStorage.setItem("theme", "dark");
//In this example, we're using localStorage.setItem() to store key-value pairs. The keys are 'username' and 'theme', and their corresponding values are 'john_doe' and 'dark', respectively.

// Retrieving data from localStorage
const username = localStorage.getItem("username");
const theme = localStorage.getItem("theme");

console.log(username); // Output: john_doe
console.log(theme); // Output: dark

// Removing data from localStorage
localStorage.removeItem("username");
/* Removing data from localStorage
In this example, we're using localStorage.removeItem() to remove the key-value pair associated with the key 'username' from localStorage.
*/

// Storing object in localStorage
const user = { name: "John Doe", email: "john@example.com" };
localStorage.setItem("user", JSON.stringify(user));
// Retrieving object from localStorage
const storedUser = JSON.parse(localStorage.getItem("user"));
console.log(storedUser); // Output: { name: 'John Doe', email: 'john@example.com' }

/*In this example, we use JSON.stringify() to serialize the user object before storing it in localStorage. When retrieving the stored string, we use JSON.parse() to deserialize it back into an object.*/
```

#### 30. What is module in JS? Explain it

Modules are reusable pieces of code that can be exported from one file and imported into another, helping to organize and encapsulate functionality.

```javascript
// math.js

// Function to add two numbers
export function add(a, b) {
  return a + b;
}

// Function to subtract two numbers
export function subtract(a, b) {
  return a - b;
}

// Function to multiply two numbers
export function multiply(a, b) {
  return a * b;
}

// Function to divide two numbers
export function divide(a, b) {
  if (b === 0) {
    throw new Error("Division by zero is not allowed.");
  }
  return a / b;
}
```

## Advance Level JavaSript

#### 1.What is Callback function? Explain callback hell with Example.

```javascript
// A callback function is a function that is passed as an argument to another function and is executed after some operation has been completed.

// Example 1:Sychoronous
function greet(name, callback) {
  console.log("Hello, " + name + "!");
  callback();
}

function sayGoodbye() {
  console.log("Goodbye!");
}

greet("Alice", sayGoodbye); // "Hello, Alice!" followed by "Goodbye!"

// Example 2: Asynchronous
function fetchData(callback) {
  setTimeout(function () {
    let data = { name: "Alice", age: 25 };
    callback(data);
  }, 2000); // Simulate a 2-second delay
}

function processData(data) {
  console.log("Data received:", data);
}

fetchData(processData); // "Data received: { name: 'Alice', age: 25 }" after 2 seconds

//  Callback hell  explantion.

/*Imagine you have a series of asynchronous operations that need to be performed one after another. Here’s how it might look with deeply nested callbacks:*/
function firstOperation(callback) {
  setTimeout(() => {
    console.log("First operation completed");
    callback();
  }, 1000);
}

function secondOperation(callback) {
  setTimeout(() => {
    console.log("Second operation completed");
    callback();
  }, 1000);
}

function thirdOperation(callback) {
  setTimeout(() => {
    console.log("Third operation completed");
    callback();
  }, 1000);
}

function fourthOperation(callback) {
  setTimeout(() => {
    console.log("Fourth operation completed");
    callback();
  }, 1000);
}

// Nested callbacks leading to callback hell
firstOperation(() => {
  secondOperation(() => {
    thirdOperation(() => {
      fourthOperation(() => {
        console.log("All operations completed");
      });
    });
  });
});
/*In this example, each operation depends on the previous one, leading to a pyramid-like structure of nested callbacks, often referred to as "callback hell."*/
```

**Refactoring Callback Hell with Promises**

```javascript
function firstOperation() {
  return new Promise((resolve) => {
    setTimeout(() => {
      console.log("First operation completed");
      resolve();
    }, 1000);
  });
}

function secondOperation() {
  return new Promise((resolve) => {
    setTimeout(() => {
      console.log("Second operation completed");
      resolve();
    }, 1000);
  });
}

function thirdOperation() {
  return new Promise((resolve) => {
    setTimeout(() => {
      console.log("Third operation completed");
      resolve();
    }, 1000);
  });
}

function fourthOperation() {
  return new Promise((resolve) => {
    setTimeout(() => {
      console.log("Fourth operation completed");
      resolve();
    }, 1000);
  });
}

// Using promise chaining
firstOperation()
  .then(secondOperation)
  .then(thirdOperation)
  .then(fourthOperation)
  .then(() => {
    console.log("All operations completed");
  })
  .catch((error) => {
    console.error(error);
  });
```

**Refactoring with Async/Await**

```javascript
function firstOperation() {
  return new Promise((resolve) => {
    setTimeout(() => {
      console.log("First operation completed");
      resolve();
    }, 1000);
  });
}

function secondOperation() {
  return new Promise((resolve) => {
    setTimeout(() => {
      console.log("Second operation completed");
      resolve();
    }, 1000);
  });
}

function thirdOperation() {
  return new Promise((resolve) => {
    setTimeout(() => {
      console.log("Third operation completed");
      resolve();
    }, 1000);
  });
}

function fourthOperation() {
  return new Promise((resolve) => {
    setTimeout(() => {
      console.log("Fourth operation completed");
      resolve();
    }, 1000);
  });
}

async function performOperations() {
  try {
    await firstOperation();
    await secondOperation();
    await thirdOperation();
    await fourthOperation();
    console.log("All operations completed");
  } catch (error) {
    console.error(error);
  }
}

performOperations();
```

**Summery**

- Callback Hell: Nested callbacks lead to hard-to-read and maintain code.
- Promises: Using .then and .catch provides a cleaner way to handle asynchronous operations.
  -m Async/Await: Makes the code look synchronous, improving readability even further and handling asynchronous flow in a straightforward manner.

#### 2.What is higher order function in Js?. Explain it

In JavaScript, a higher-order function is a function that either takes one or more functions as arguments, returns a function, or both.

- **Accepts functions as arguments**: A higher-order function can take other functions as parameters.
- **Returns a function**: It can produce a new function as its output.

**1. Functions as Arguments**
A common example of a higher-order function that takes another function as an argument is the Array.prototype.map method.

```javascript
const numbers = [1, 2, 3, 4, 5];

// 'map' takes a function as an argument and applies it to each element in the array
const doubled = numbers.map(function (num) {
  return num * 2;
});

console.log(doubled); // Output: [2, 4, 6, 8, 10]
//In this example, map is a higher-order function because it accepts a function (the callback) as its argument.
```

**2. Functions that Return Functions**
Another example is a function that returns another function. This is often used for creating closures or currying.

```javascript
function createMultiplier(multiplier) {
  return function (number) {
    return number * multiplier;
  };
}

const double = createMultiplier(2);
const triple = createMultiplier(3);

console.log(double(5)); // Output: 10
console.log(triple(5)); // Output: 15
/*Here, createMultiplier is a higher-order function because it returns a new function that multiplies its input by the specified multiplier.*/
```

**3. Combining Both Concepts**
Higher-order functions can also both take a function as an argument and return a function. For example:

```javascript
function modifyArray(arr, modifierFunction) {
  return function () {
    return arr.map(modifierFunction);
  };
}

const numbers = [1, 2, 3, 4, 5];

const doubleNumbers = modifyArray(numbers, function (num) {
  return num * 2;
});

console.log(doubleNumbers()); // Output: [2, 4, 6, 8, 10]

/* In this example, modifyArray is a higher-order function that takes an array and a function (the modifierFunction) as arguments and returns a new function. When this returned function is called, it applies the modifierFunction to each element of the array.*/
```

#### 3.What is promise and async-await in javaScript. Explain with example

on

**Promise**

A promise is an object representing the eventual completion or failure of an asynchronous operation.

```javascript
function fetchData() {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      const data = "Hello, World!";
      resolve(data);
    }, 1000);
  });
}

fetchData()
  .then((data) => {
    console.log(data); // After 1 second, "Hello, World!" will be logged
  })
  .catch((error) => {
    console.error(error);
  });
/*In this example, fetchData returns a promise. When the asynchronous operation completes successfully, the promise is resolved with the data. If it fails, the promise is rejected.*/
```

**async-await**

async and await provide a way to work with promises that is more synchronous in style.

```javascript
function fetchData() {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      const data = "Hello, World!";
      resolve(data);
    }, 1000);
  });
}

async function handleData() {
  try {
    const data = await fetchData();
    console.log(data); // After 1 second, "Hello, World!" will be logged
  } catch (error) {
    console.error(error);
  }
}

handleData();
/*In this example, handleData is an async function. Inside it, await is used to wait for the fetchData promise to resolve before logging the data. If fetchData rejects, the error is caught in the catch block.*/
```

## Mastering Level JavaScript

#### 1.What is closure?

A closure is a combination of a function and the lexical environment in which it was declared. It allows a function to access variables from its outer scope even after that scope has closed.

```javascript
function outerFunction() {
  let outerVariable = "I am from outer function";

  function innerFunction() {
    console.log(outerVariable); // Accessing outerVariable from outerFunction
  }

  // Returning innerFunction
  return innerFunction;
}

let closureFunction = outerFunction();
closureFunction(); // Output: "I am from outer function"
```

#### 2.What is prototype in Js?

In JavaScript, a prototype is an object from which other objects inherit properties. Every JavaScript object has a prototype property, which allows it to inherit methods and properties from other objects.

```javaScript
// Creating a prototype object
var animal = {
sound: "Animal sound",
makeSound: function() {
console.log(this.sound);
}
};

// Creating a new object using the prototype
var dog = Object.create(animal);
dog.sound = "Woof!";

// Calling method from the prototype
dog.makeSound(); // Output: Woof!
```

In this example, animal is a prototype object with a sound property and a makeSound method. The dog object is created using Object.create(animal), inheriting properties and methods from the animal prototype

#### 3.What is prototype inheritance & Es6 Class in Js?

Inheritance in JavaScript is a mechanism by which an object or class can inherit properties and methods from another object or class.  
There are two main ways to achieve inheritance in JavaScript: using prototypes (prototype-based inheritance) and using the class syntax introduced in ES6 (class-based inheritance).

```javascript
//- Prototype-Based Inheritance
//In prototype-based inheritance, objects inherit directly from other objects. Here's an example:

// Parent constructor function
function Person(name, age) {
this.name = name;
this.age = age;
}

// Adding a method to the prototype of Person
Person.prototype.greet = function () {
console.log(`Hello, my name is ${this.name} and I am ${this.age} years old.`);
};

// Child constructor function
function Student(name, age, grade) {
Person.call(this, name, age); // Call the Person constructor with 'this' context
this.grade = grade;
}

// Setting the prototype of Student to an instance of Person
Student.prototype = Object.create(Person.prototype);
Student.prototype.constructor = Student; // Resetting the constructor property

// Adding a method to the prototype of Student
Student.prototype.study = function () {
console.log(`${this.name} is studying.`);
};

// Creating an instance of Student
const student1 = new Student('Alice', 20, 'A');

student1.greet(); // Hello, my name is Alice and I am 20 years old.
student1.study(); // Alice is studying.

/*###### Prototype Based In heritance

- Person Constructor Function: Defines properties name and age.
- greet Method: Added to Person.prototype, making it available to all instances of Person.
- Student Constructor Function: Inherits properties from Person using Person.call(this, name, age).
- Inheritance Setup: Student.prototype is set to an instance of Person, and constructor is reset to Student.
- study Method: Added to Student.prototype.*/





//Class-Based Inheritance
//With ES6, JavaScript introduced the class syntax, which provides a more straightforward and familiar way to set up inheritance.
// Parent class
class Person {
constructor(name, age) {
this.name = name;
this.age = age;
}

greet() {
console.log(
`Hello, my name is ${this.name} and I am ${this.age} years old.`
);
}
}

// Child class
class Student extends Person {
constructor(name, age, grade) {
super(name, age); // Call the constructor of the parent class
this.grade = grade;
}

study() {
console.log(`${this.name} is studying.`);
}
}

// Creating an instance of Student
const student1 = new Student('Alice', 20, 'A');

student1.greet(); // Hello, my name is Alice and I am 20 years old.
student1.study(); // Alice is studying.

/*###### Class based In heritance

- Person Class: Defines properties and methods in the constructor and methods section.
- Student Class: Uses extends to inherit from Person. The super keyword calls the parent constructor.
- Methods: Both greet and study a
*?
```
