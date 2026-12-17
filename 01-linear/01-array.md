# A. Array

An **array** stores multiple elements in an **ordered collection**.

```javascript
const numbers = [10, 20, 30, 40, 50];
```

---

## Visual Representation

| Index | 0  | 1  | 2  | 3  | 4  |
| ----- | -- | -- | -- | -- | -- |
| Value | 10 | 20 | 30 | 40 | 50 |

---

## JavaScript Operations

```javascript
const numbers = [10, 20, 30];

// Access
console.log(numbers[0]); // 10

// Insert at end
numbers.push(40);

// Remove from end
numbers.pop();

// Update
numbers[1] = 25;

// Search
console.log(numbers.includes(30)); // true
```

---

## ⚠️ Important

**Array indexing starts at zero.** The first element is at index `0`, and the last is at `length - 1`.

---

## Time Complexity

| Operation             | Typical Time Complexity |
| --------------------- | ----------------------- |
| Access by index       | **O(1)**                |
| Search                | **O(n)**                |
| Add at end            | **O(1)** amortized      |
| Insert at beginning   | **O(n)**                |
| Delete at beginning   | **O(n)**                |
