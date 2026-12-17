# 📚 Data Structures and Algorithms (DSA)

> A beginner-friendly guide to how data is organized, stored, and processed efficiently.

## 📑 Table of Contents

1. [What is a Data Structure?](#1-what-is-a-data-structure)
2. [Why do we need Data Structures?](#2-why-do-we-need-data-structures)
3. [Classification of Data Structures](#3-classification-of-data-structures)
4. [Time Complexity at a Glance](#4-time-complexity-at-a-glance)
5. [Where to Start](#5-where-to-start)

---

## 1. What is a Data Structure?

A **data structure** is a way of organizing and storing data in a computer so that we can use it efficiently.

Imagine you have **1,000 employee records**. You want to:

- 🔍 Find an employee by ID
- ➕ Add a new employee
- ❌ Delete an employee
- ✏️ Update an employee's salary
- 📊 Sort employees by salary

How you organize those records affects how efficiently you can perform these operations.

---

## 2. Why do we need Data Structures?

Consider two situations:

- **Situation A:** You want to find an employee using their ID.
- **Situation B:** You want to maintain a history of recently visited pages.

Both need data storage, but they have different requirements.

| Requirement                             | Suitable Data Structure                      |
| --------------------------------------- | -------------------------------------------- |
| Store a list of employees               | **[Array](01-linear/01-array/README.md)**           |
| Quickly find records by key             | **[Hash Map](03-associative/hash%20map.md)** |
| Store unique items and check membership | **[Hash Set](03-associative/hash%20set.md)** |
| Maintain browser history                | **[Stack](01-linear/03-stack.md)**           |
| Manage customer waiting list            | **[Queue](01-linear/04-queue.md)**           |
| Represent hierarchical data             | **[Tree](02-non-linear/01-tree.md)**         |
| Represent social connections            | **[Graph](02-non-linear/02-graph.md)**       |

---

## 3. Classification of Data Structures

There are **three major categories**:

| Category           | How elements are arranged                         | Structures                                                                                                                                 |
| ------------------ | ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| 🔗 **Linear**      | Sequentially, one after another                   | [Array](01-linear/01-array/README.md), [Linked List](01-linear/02-linked-list.md), [Stack](01-linear/03-stack.md), [Queue](01-linear/04-queue.md) |
| 🌳 **Non-linear**  | Hierarchically or in a network                    | [Tree](02-non-linear/01-tree.md), [Graph](02-non-linear/02-graph.md)                                                                       |
| 🗝️ **Associative** | Directly by a **key** (or value), not by position | [Hash Map](03-associative/hash%20map.md), [Hash Set](03-associative/hash%20set.md)                                                         |

```text
Data Structures
├── Linear
│   ├── Array
│   ├── Linked List
│   ├── Stack
│   └── Queue
├── Non-linear
│   ├── Tree
│   └── Graph
└── Associative
    ├── Hash Map   (key-value pairs)
    └── Hash Set   (unique values only)
```

---

## 4. Time Complexity at a Glance

> **Time complexity** describes how the amount of work an algorithm performs grows as the input size increases.

For example, accessing an element by its index takes the same time no matter how big the array is:

```javascript
const numbers = [10, 20, 30, 40, 50];

console.log(numbers[2]); // Constant time, regardless of array size
```

### Common Big O complexities

| Complexity     | Meaning      | Example                |
| -------------- | ------------ | ---------------------- |
| **O(1)**       | Constant     | Array index access     |
| **O(log n)**   | Logarithmic  | Binary search          |
| **O(n)**       | Linear       | Linear search          |
| **O(n log n)** | Linearithmic | Merge sort             |
| **O(n²)**      | Quadratic    | Nested-loop comparison |

![Big O growth curves: O(1), O(log n), O(n), O(n log n), O(n²), O(2ⁿ), O(n!)](images/time-complexity.png)

_Time grows with input size n. Curves that stay flat (O(1), O(log n)) scale well; curves that shoot up (O(2ⁿ), O(n!)) quickly become impractical._

_Image credit: "Big O Notation for Tech Babies: Ice Cream Analogy" by Rare_Breed, via [Medium](https://medium.com/@Rare_Breed/big-o-notation-for-tech-babies-ice-cream-analogy-f16a762a9ee5)._

### Example: O(n)

```javascript
function printNumbers(numbers) {
  for (const number of numbers) {
    console.log(number);
  }
}
```

- 5 elements → 5 iterations
- 100 elements → 100 iterations
- 1,000 elements → 1,000 iterations

The work grows proportionally with input size, so the complexity is **O(n)**.

---

## 5. Where to Start

If you're new to data structures, read the pages in this order:

1. 🧱 [Array](01-linear/01-array/README.md): the simplest structure, and the basis for many others.
2. 🔗 [Linked List](01-linear/02-linked-list.md): how data can be connected without a fixed index.
3. 📥 [Stack](01-linear/03-stack.md) and [Queue](01-linear/04-queue.md): restricted ways of adding and removing items.
4. ⚡ [Hash Map](03-associative/hash%20map.md) and [Hash Set](03-associative/hash%20set.md): fast lookup by key or value.
5. 🌳 [Tree](02-non-linear/01-tree.md) and [Graph](02-non-linear/02-graph.md): data organized in hierarchies and networks.
