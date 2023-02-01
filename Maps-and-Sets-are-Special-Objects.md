# Maps
A map is an object that holds a key value pair.

```
const fruit = new Map();

fruit.set(1, 'Banana');
fruit.set(2, 'Apple');
fruit.set(3, 'Strawberry');

document.getElementById('output').innerHTML = fruit.get(2);

fruit.delete(2);
```

The key and the value can be anything.
```
fruit.set(4, {
    type: 'Orange',
    color: 'orange',
    flavor: 'orangey'
});

document.getElementById('output').innerHTML = fruit.get(4).flavor;

```

Getting started with using Map!

```
const users = new Map();

users.set({
    name: 'Alyssa',
    email: 'alyssa@example.com'
}, function(user){
    document.getElementById('output').innerHTML += `${user.name} (${user.email}) <br>`;
});

users.set({
    name: 'Ashley',
    email: 'ashley@example.com'
}, function(user){
    document.getElementById('output').innerHTML += `(${user.email}) ${user.name} <br>`;
});
```

The `value` is the function. The `key` is what we set in the map.

```
users.forEach((value, key) => {
    value(key);
});
```

Another method is a `has` method where we pass in an idea. It will turn into a boolean (true or false) if the item exists in the map.
```
let userAshleyExists = users.has({
    name: 'Ashley',
    email: 'ashley@example.com'
});
console.log('userAshleyExists: ', userAshleyExists);
```

With this, it should return `true` because the item DOES exist in the map. However, spoiler alert: console log reveals false because although an item shows in the `users` map, it's not the same object as if they are two different keys. 

So we create an object:
```
const userAshley = {
    name: 'Ashley',
    email: 'ashley@example.com'
};
```
And insert object like so:
```
users.set(userAshley, function(user){
    document.getElementById('output').innerHTML += `(${user.email}) ${user.name} <br>`;
});

users.forEach((value, key) => {
    value(key);
});

let userAshleyExists = users.has(userAshley);

console.log('userAshleyExists: ', userAshleyExists);
```
The console log will return true! :)
![image](https://user-images.githubusercontent.com/38295612/215956046-8f7e64f0-e5e5-4079-b852-70fbb30a771a.png)

# Sets
Sets only contain values, not keys.
```
const fruit = new Set();
```
Sets also do not allow duplicate values. If a duplicate exists, it will not show as an error in the console log. It will simply ignore it.
```
fruit.add('Banana');
fruit.add('Apple');
fruit.add('Strawberry');

fruit.forEach(value => {
    document.getElementById('output').innerHTML += '<br>' + value;
});
```
![image](https://user-images.githubusercontent.com/38295612/215956260-7f80b2cb-3cac-473c-95ce-46cc3dde000e.png)
