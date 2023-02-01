When we use modules, there is no need to run bundlers first.
We created a separate file for `users.js` and then export with the users attributes.
```

const users = [
    {
        name: 'Aragorn',
        email: 'aragorn@example.com',
        stars: 5
    },
    {
        name: 'Frodo',
        email: 'frodo@example.com',
        stars: 9
    },
    {
        name: 'Sam',
        email: 'sam@example.com',
        stars: 1
    }
];

let currentUser = 2;

export {
    users, currentUser
}
```
Then we `import` the `./users.js` file. (Note: Must ensure that the file path is correct.)
```
import { users, currentUser } from './users.js'; 
import helper from './helper.js';

document.getElementById('output').innerHTML = users[currentUser].name;
```
On the `index.html`, we must allow importing of scripts (`<script type="module" src="main.js"></script>`) into the `main.js` file.
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Modern JavaScript Basics</title>
</head>
<body>
    <div class="wrapper">
        <div id="output"></div>
        <br>
        <button id="btn">Click Me</button>
    </div>
    <script src="main.js"></script>
    <script type="module" src="main.js"></script>
</body>
</html> 
```
We will get the following output:
![image](https://user-images.githubusercontent.com/38295612/215967279-6712fccf-931c-4a25-bc7c-1024a9978e96.png)

If we're exporting one thing from it, we could specify a lot less. For instance, let's use a `helper`.
```
const helper = (arr) => {
return arr.map(item => item.toUpperCase());
}

// We don't need to export each attribute because
// only one is being exported.
export default helper
}
```

We could clean up by exporting default only. It works just the same way.
```
export default (arr) => {
    return arr.map(item => item.toUpperCase());
```
![image](https://user-images.githubusercontent.com/38295612/215967279-6712fccf-931c-4a25-bc7c-1024a9978e96.png)
