# Lesson Overview
Note: Some parts of these notes were taken verbatim so really credit to [Andrew Schmelyun](https://laracasts.com/series/modern-javascript-basics) for teaching this course.

The declarations we use in JavaScript is `var`. Now we split the declarations into two in modern JS: `let`, and `const`. 

For this lesson, we learn the following:
- What are the differences between `var`, `let`, and `const`?
  - Block Scope
  - Global Properties
- What are the differences between `let` and `const`?
- When should we use `let` and `const`?

# `var`, `let`, and `const`: Block Scope
The difference between `var`, `let`, and `const` is how the variables are scoped.

`var` is scoped to a function level. For example, if we run the following code:
```
'use strict';

var name = 'Alyssa';

function init () {
    if (true) {
        var email = "alyssa@example.com";
    }

    document.getElementById('output').innerHTML = email;

}
```
This will be our output:

![Screen Shot 2022-12-29 at 3 46 33 PM](https://user-images.githubusercontent.com/38295612/210021796-a113c197-8ee2-4be5-b5fd-d4710b4470c3.png)

On the other hand, `let` and `scope` are block scoped.

**Block Scope** means that the declarations are scoped to individual blocks of code in JavaScript. A block is anything that's between two sets of brackets. For example, if we change the previously mentioned code with a `let`, it will not work:
```
'use strict';

var name = 'Alyssa';

function init () {
    if (true) {
        let email = "alyssa@example.com";
    }

    document.getElementById('output').innerHTML = email;

}
```
![Screen Shot 2022-12-29 at 2 54 55 PM](https://user-images.githubusercontent.com/38295612/210022743-da549d09-b9ac-4a07-b12d-e2eff16cad1b.png)

The reason is that it is limited to this block of code and it's not accessible outside of it:
```
function init () {
    if (true) {
        let email = "alyssa@example.com";
    }
```
The solution is to copy/paste `document.getElementById('output').innerHTML = email;` underneath the block, and it will work:
```
function init () {
    if (true) {
        let email = "alyssa@example.com";
    }
document.getElementById('output').innerHTML = email;
```
![Screen Shot 2022-12-29 at 2 57 24 PM](https://user-images.githubusercontent.com/38295612/210024051-e44f9527-5406-49e1-a381-36836fc71233.png)

Questions:
- What if we create a variable underneath `document.getElementById('output').innerHTML = email;` as seen below?
```
function init () {
    
    document.getElementById('output').innerHTML = email;
    
    var email = "alyssa@example.com";

}
```
The result will be undefined, even though the email exists. No errors will appear in the console. JS will take the variable declarations `var email = "alyssa@example.com";` and place it at the top of the code as undefined. 

The code expects `email` but it doesn't have a defined value. `document.getElementById('output').innerHTML = email;` is referencing an `email` that is set, but `email` is not a defined value.

![Screen Shot 2022-12-29 at 2 58 30 PM](https://user-images.githubusercontent.com/38295612/210024231-870f0ed9-a3cd-4843-9b03-775f46e5dda3.png)

- What if we swap it out with `let` or `cont` as seen below?
```
function init () {
    
    document.getElementById('output').innerHTML = email;
    
    let email = "alyssa@example.com";

}
```
```
function init () {
    
    document.getElementById('output').innerHTML = email;
    
    const email = "alyssa@example.com";

}
```
An error will appear for both because we cannot access `email` before initialization.

![Screen Shot 2022-12-29 at 3 00 07 PM](https://user-images.githubusercontent.com/38295612/210024474-feddea47-b14a-410d-9a9d-7bbe0a57e985.png)

# `var`, `let`, and `const`: Global Properties
Another difference between the three is how they handle global properties.
[WIP]

![Screen Shot 2022-12-29 at 3 12 48 PM](https://user-images.githubusercontent.com/38295612/210024748-a0c19f77-90b8-4aee-adea-8d122559316c.png)

![Screen Shot 2022-12-29 at 3 13 33 PM](https://user-images.githubusercontent.com/38295612/210024762-11b65830-6e35-4495-b9ab-b0fd4f58e80d.png)

![Screen Shot 2022-12-29 at 3 15 06 PM](https://user-images.githubusercontent.com/38295612/210024769-fa468931-7b5f-4408-88d2-5b49893fb60a.png)

![Screen Shot 2022-12-29 at 3 20 13 PM](https://user-images.githubusercontent.com/38295612/210024776-f7d430c7-7dc1-4e2b-a479-350a9667ee03.png)

![Screen Shot 2022-12-29 at 3 28 03 PM](https://user-images.githubusercontent.com/38295612/210024781-c481fbb4-8b8c-4ebc-9491-49d2c229f622.png)

