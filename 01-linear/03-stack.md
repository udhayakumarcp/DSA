# C. Stack

A **stack** is a linear data structure that follows the **LIFO** rule: **Last In, First Out**. The element added most recently is the first one removed.

> 🍽️ Think of a stack of plates: you add and remove plates from the top only.

---

## Visual Representation

```
        ┌─────┐
  top → │ 40  │  ← last in, first out
        ├─────┤
        │ 30  │
        ├─────┤
        │ 20  │
        ├─────┤
        │ 10  │  ← first in
        └─────┘
```

---

## Core Operations

| Operation | Description                          |
| --------- | ------------------------------------ |
| `push`    | Add an element to the top            |
| `pop`     | Remove and return the top element    |
| `peek`    | Read the top element without removing it |
| `isEmpty` | Check whether the stack has no items |

---

## JavaScript Example

```javascript
const stack = [];

// Push
stack.push(10);
stack.push(20);
stack.push(30);

// Peek
console.log(stack[stack.length - 1]); // 30

// Pop
console.log(stack.pop());            // 30
console.log(stack.pop());            // 20

// Check empty
console.log(stack.length === 0);     // false
```

---

## Real-World Uses

- **Browser history:** the back button returns to the most recent page.
- **Undo/redo:** the most recent action is undone first.
- **Function calls:** the call stack tracks which function runs next.
- **Expression evaluation:** matching brackets and parsing expressions.

---

## Time Complexity

| Operation | Typical Time Complexity |
| --------- | ----------------------- |
| `push`    | **O(1)** amortized      |
| `pop`     | **O(1)**                |
| `peek`    | **O(1)**                |
| Search    | **O(n)**                |

---

## ⚠️ Important

A stack only gives access to its **top** element. To reach a deeper element, you must pop the elements above it first.
