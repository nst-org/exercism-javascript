
## Output: return value

A JavaScript function can send a value back to the place where it was called. We use the `return` keyword to do this.

The returned value can be stored in a variable, used in a calculation, or printed using `console.log()`.

### Example 1: Returning a value

```javascript
function add(a, b) {
  return a + b;
}

const result = add(2, 3);

console.log(result);
// => 5
```

In this example:

- `add(a, b)` takes two numbers.
- `return a + b` sends their sum back.
- `add(2, 3)` returns `5`.
- The returned value is stored in the `result` variable.

### Example 2: Function without a return statement

A function does not always need a `return` statement. If a function does not return a value, JavaScript automatically returns `undefined`.

```javascript
function sayHello() {
  console.log("Hello!");
}

const result = sayHello();

console.log(result);
// => Hello!
// => undefined
```

In this example:

- `console.log("Hello!")` displays a message.
- The function does not have a `return` statement.
- Therefore, its returned value is `undefined`.

### Example 3: Using return with a string

A function can also return text instead of numbers.

```javascript
function getName() {
  return "Alex";
}

const name = getName();

console.log(name);
// => Alex
```

Here, the function returns the string `"Alex"`, which is stored in the `name` variable.

### Important: return vs console.log()

- `return` sends a value back from a function.
- `console.log()` displays a value in the console.
- `console.log()` does not automatically return that value from the function.

When nothing is returned from a function, its return value is `undefined`.
