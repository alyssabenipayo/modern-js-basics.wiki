# Overview
Note: Some parts of these notes were taken verbatim so really credit to [Andrew Schmelyun](https://laracasts.com/series/modern-javascript-basics) for teaching this course.

The declarations we use in JavaScript is `var`. Now we split the declarations into two in modern JS: `let`, and `const`. 

For this lesson, we learn the following:
- What are the differences between `var`, `let`, and `const`?
- What are the differences between `let` and `const`?
- When should we use `let` and `const`?

# `var`, `let`, and `const`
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
