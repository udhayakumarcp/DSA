# A. Array

An **array** is a list of values stored one after another, in order. Each value has an **index** that gives its position. Counting starts at **0**.

```javascript
const numbers = [10, 20, 30, 40, 50];
```

Accessing a value by index is fast, but searching or inserting at the beginning can be slow on large arrays.

| Operation             | JavaScript            | Complexity         |
| --------------------- | --------------------- | ------------------ |
| Access by index       | `arr[index]`          | **O(1)**           |
| Search                | `arr.includes(value)` | **O(n)**           |
| Add at end            | `arr.push(value)`     | **O(1)** amortized |
| Remove from end       | `arr.pop()`           | **O(1)**           |
| Add at beginning      | `arr.unshift(value)`  | **O(n)**           |
| Remove from beginning | `arr.shift()`         | **O(n)**           |

📖 **[Read the full array guide →](array.md)**: memory layout, static vs dynamic arrays, operations with examples, and traversal.
