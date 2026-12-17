# Queue

A **queue** is a linear data structure that follows the **FIFO** rule: **First In, First Out**. The element added first is the first one removed.

> 🎟️ Think of a ticket line: the person who joined first is served first.

---

## Visual Representation

```
  front →  ┌─────┐  ┌─────┐  ┌─────┐  ┌─────┐  ← rear
           │ 10  │  │ 20  │  │ 30  │  │ 40  │
           └─────┘  └─────┘  └─────┘  └─────┘
           ▲ dequeue here          enqueue here ▲
```

---

## Core Operations

| Operation   | Description                                  |
| ----------- | -------------------------------------------- |
| `enqueue`   | Add an element to the rear                   |
| `dequeue`   | Remove and return the front element          |
| `peek`      | Read the front element without removing it   |
| `isEmpty`   | Check whether the queue has no items         |

---

## JavaScript Example

```javascript
const queue = [];

// Enqueue
queue.push(10);
queue.push(20);
queue.push(30);

// Peek
console.log(queue[0]);              // 10

// Dequeue
console.log(queue.shift());         // 10
console.log(queue.shift());         // 20

// Check empty
console.log(queue.length === 0);    // false
```

---

## Real-World Uses

- **Customer waiting list:** the first customer to arrive is served first.
- **Print spooler:** documents print in the order they were sent.
- **Task scheduling:** jobs are processed in arrival order.
- **Breadth-first search:** nodes are explored level by level.

---

## Time Complexity

| Operation | Typical Time Complexity                          |
| --------- | ------------------------------------------------ |
| `enqueue` | **O(1)** amortized                               |
| `dequeue` | **O(1)** with a linked list or circular buffer; **O(n)** with a plain JavaScript array's `shift()` |
| `peek`    | **O(1)**                                         |
| Search    | **O(n)**                                         |

---

## ⚠️ Important

Only the **front** element is directly accessible. Because JavaScript's `shift()` re-indexes the array, production code often uses a linked list or a head-index pointer for large queues.
