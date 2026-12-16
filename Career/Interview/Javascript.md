
## Closures

A closure is when a function remembers the variables from its lexical scope, even after the outer function has finished executing.

In simple terms:

    A closure gives you access to variables defined outside of the current function, even after that outer function has returned.
    

### Use Cases of Closures

- Data privacy/encapsulation:
```js
function createSecret() {
  const secret = '🥷 ninja code';
  return function () {
    return secret;
  };
}

const getSecret = createSecret();
console.log(getSecret()); // 🥷 ninja code
```
- Factories (function the creates functions)
- Memoization / caching
- Event handlers or async behavior that needs to 'remember' a variable

### Memoization
Memoization is an optimization technique where you cache the result of expensive function calls and return the cached result when the same inputs occur again.

## Event Loop
The **Event Loop** is what allows JavaScript (which is single-threaded) to handle **non-blocking, asynchronous operations** — like timers, network requests, or file I/O — without freezing the app.
### How it works
There are 3 main parts involved:
1. **Call Stack** – Where functions are executed.
2. **Web APIs** – Browser or Node.js features like `setTimeout`, `fetch`, etc.
3. **Callback Queue (Task Queue)** – Where completed async tasks wait to be executed.

The **Event Loop** continuously checks:  
Is the call stack empty?  
	If yes, it takes the next function from the **callback queue** and pushes it to the stack.


### Real Use Cases:
- Network calls with `fetch()`
- Database access in Node.js
- Reading files (`fs.readFile`)
- Waiting for user interaction (like a button click)


## Array/Object Manipulations Methods
Using map, filter, and reduce

1. map()
		Transforms each element in an array and returns a new array
		Use map() when you want the same number of items back but changed/modified in some way
```js
const nums = [1,2,3];
const doubled = nums.map(n => n * 2);
```

2. filter()
		Keeps only the elements that match a condition
		Use filter() when you want to remove some items or the resulting array may have fewer elements
```js
const nums = [1,2,3,4];
const doubled = nums.filter(n => n % 2 === 0);
```

3. reduce()
		Reduces an array  to a single value
		Use reduce() when you want to combine everything (sum , max, count, etc) or build a new object or structure
```js
const nums = [1, 2, 3, 4];
const sum = nums.reduce((acc, curr) => acc + curr, 0); 
// 10
```

### reduce() basic structure
```js
array.reduce((acc, curr) => {
  // logic to update acc
  return updatedAcc;
}, initialValue);

```

| Parameter      | What it means                                                            |
| -------------- | ------------------------------------------------------------------------ |
| `acc`          | Short for "accumulator" — it remembers the result from the previous step |
| `curr`         | The current item in the array being processed                            |
| `initialValue` | The starting value of the accumulator                                    |


## Destructuring and Spread Operators
Destructuring is a way to unpack values from arrays or properties from objects into variables.

Array Destructuring
```js
const arr = [1, 2, 3];
const [a, b, c] = arr;

console.log(a); // 1
console.log(b); // 2
console.log(c); // 3
```

Object Destructuring
```js
const user = { name: 'Raymond', age: 23 };
const { name, age } = user;
//by default, when you destructure an object, the variable name must match the property (key) name.

console.log(name); // Raymond
console.log(age);  // 23

///renaming keys while destructing
const { name: fullName, age: userAge } = user;

console.log(fullName); // "Raymond"
console.log(userAge);  // 23
```

### Spread Operators(...)
Used to expand an array or object

Copy an array:
```js
const nums = [1, 2, 3];
const copy = [...nums]; // [1, 2, 3]
```
Reason why a spread operator is used and not `nums` is because it does not create a copy, it just create a reference to the same array. So if you were to edit copy, you'll also be altering nums.

Combine arrays:
```js
const more = [4, 5];
const combined = [...nums, ...more]; // [1, 2, 3, 4, 5]
```

Copy/extend objects:
```js
const user = { name: 'Raymond' };
const updated = { ...user, age: 23 }; // { name: 'Raymond', age: 23 }
```
Why do this when you can just add a new property normally?

Use it when:
- You want to preserve immutability (e.g., in React state updates)
- You're working in a shared codebase where changes to one object could break things unexpectedly
- You want to avoid side effects

### Rest Operators(...)
Used to gather remaining elements or properties

Rest in arrays:
```js
const [first, ...rest] = [1, 2, 3, 4];
console.log(first); // 1
console.log(rest);  // [2, 3, 4]
```

Rest in objects:
```js
const { name, ...otherProps } = { name: 'Raymond', age: 23, job: 'Dev' };
console.log(name);       // Raymond
console.log(otherProps); // { age: 23, job: 'Dev' }
```