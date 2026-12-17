# Arrays: Internals and Operations

Let's move to the first major data structure: **Array**.

We'll learn not just how to use arrays in JavaScript, but also how they work internally and why certain operations are faster than others.

---

## 1. What is an Array?

An **array** is an ordered collection of elements, accessible using **indexes**.

```javascript
const numbers = [10, 20, 30, 40, 50];
```

### Visual representation

| Index | 0   | 1   | 2   | 3   | 4   |
| ----- | --- | --- | --- | --- | --- |
| Value | 10  | 20  | 30  | 40  | 50  |

For example:

```javascript
console.log(numbers[0]); // 10
console.log(numbers[2]); // 30
console.log(numbers[4]); // 50
```

### Indexing starts at zero

The first item is at index `0`, and the last item is at index `length - 1`.

For example, the `numbers` array has 5 items, with indexes `0` to `4`. So `numbers.length - 1` is `4`, which points to `50`.

---

## 2. How Are Arrays Stored in Memory?

This is an important concept.

In a traditional fixed-size array, elements occupy **contiguous memory locations**.

Imagine each element occupies **4 bytes**.

### Illustrative memory representation

| Element | 10   | 20   | 30   | 40   | 50   |
| ------- | ---- | ---- | ---- | ---- | ---- |
| Address | 1000 | 1004 | 1008 | 1012 | 1016 |

Because the elements are stored consecutively, the computer can calculate an element's address directly.

The formula is:

$$
\text{Address} = \text{BaseAddress} + (\text{Index} \times \text{ElementSize})
$$

For example:

- Base address = `1000`
- Index = `3`
- Element size = `4` bytes

$$
1000 + (3 \times 4) = 1012
$$

That's why accessing an array element by index is **O(1)** in a traditional array.

> **Important JavaScript distinction:** JavaScript arrays are dynamic objects, not guaranteed to be traditional contiguous fixed-size arrays. Engines such as V8 optimize common array representations, but their internal implementation can vary.

---

## 3. Static Array vs Dynamic Array

| Static array                          | Dynamic array                         |
| ------------------------------------- | ------------------------------------- |
| Fixed capacity                        | Can grow or shrink                    |
| Size decided during allocation        | Capacity can change                   |
| Resizing requires new storage         | Runtime handles resizing              |
| Common in lower-level languages       | JavaScript arrays behave dynamically  |

Example in JavaScript:

```javascript
const numbers = [10, 20, 30];

numbers.push(40);
numbers.push(50);

console.log(numbers);
```

Output:

```text
[10, 20, 30, 40, 50]
```

JavaScript automatically manages the array's growth.

---

## 4. Common Operations in JavaScript

We will use this array for the examples:

```javascript
let fruits = ["Apple", "Banana", "Orange"];
```

### 4.1 Access: read a value by its index

```javascript
console.log(fruits[0]); // Apple
```

You jump straight to the box you want, so this is very fast.

### 4.2 Search: check whether a value exists

```javascript
console.log(fruits.includes("Banana")); // true
```

The computer may need to look at every item to find the value, so it is slower on large arrays.

### 4.3 Insert: add a value

```javascript
fruits.push("Mango"); // add at the end
```

`push` adds the new value to the end of the array. Adding at the end is fast.

```javascript
fruits.unshift("Kiwi"); // add at the beginning
```

`unshift` adds the new value to the beginning. Every existing item must move one position to the right to make room, so it is slower on large arrays.

### 4.4 Update: change a value at an index

```javascript
fruits[1] = "Grapes"; // Banana is replaced by Grapes
```

Changing a value at a known index is fast, because you go straight to that position.

### 4.5 Delete: remove a value

```javascript
fruits.pop(); // remove from the end
```

`pop` removes the value at the end of the array. This is fast.

```javascript
fruits.shift(); // remove from the beginning
```

`shift` removes the first value. Every remaining item must move one position to the left, so it is slower on large arrays.

### 4.6 Full example and output

```javascript
let fruits = ["Apple", "Banana", "Orange"];

console.log(fruits[0]);                 // Apple
console.log(fruits.includes("Banana")); // true

fruits.push("Mango");
fruits[1] = "Grapes";
fruits.pop();

console.log(fruits); // [ 'Apple', 'Grapes', 'Orange' ]
```

---

## 5. Time Complexity Summary

Time complexity tells you how the time an operation takes grows as the array gets bigger.

- **O(1)**: takes the same time no matter how big the array is.
- **O(n)**: takes longer as the array grows. With `n` items, it may check up to `n` of them.

| Operation             | Example                     | Typical Time Complexity | Why?                                                                |
| --------------------- | --------------------------- | ----------------------- | ------------------------------------------------------------------- |
| Access by index       | `fruits[0]`                 | **O(1)**                | You jump directly to the position.                                  |
| Search                | `fruits.includes("Banana")` | **O(n)**                | You may have to check every item.                                   |
| Insert at end         | `fruits.push("Mango")`      | **O(1)** amortized      | Usually fast. Occasionally the array must grow, which takes longer. |
| Insert at beginning   | `fruits.unshift("Kiwi")`    | **O(n)**                | Every existing item must shift one position to the right.           |
| Update by index       | `fruits[1] = "Grapes"`      | **O(1)**                | You jump directly to the position and overwrite it.                 |
| Delete from end       | `fruits.pop()`              | **O(1)**                | Removes the last item; nothing else moves.                          |
| Delete from beginning | `fruits.shift()`            | **O(n)**                | Every remaining item must shift one position to the left.           |
| Insert in middle      | `splice()`                  | **O(n)**                | Every item after the insertion point must shift to make room.       |

---

## 6. Why Some Operations Are Slower

The complexity of every operation is summarized in [section 5](#5-time-complexity-summary). Here is why some operations are faster than others.

### Why are `push()` and `pop()` generally faster than `shift()` and `unshift()`?

#### Adding at the end

```javascript
const arr = [10, 20, 30];

arr.push(40);
```

```text
[10, 20, 30, 40]
```

**Usually O(1) amortized.** The new element is added at the end.

#### Adding at the beginning

```javascript
const arr = [10, 20, 30];

arr.unshift(5);
```

```text
[5, 10, 20, 30]
```

**O(n).** Existing elements need to be shifted to make room.

---

## 7. Practical Coding: Array Traversal

**Traversal** means visiting every element in an array.

```javascript
const numbers = [10, 20, 30, 40, 50];

for (let i = 0; i < numbers.length; i++) {
  console.log(numbers[i]);
}
```

Output:

```text
10
20
30
40
50
```

**Time complexity:** O(n).

### Other ways to traverse

```javascript
// for...of
for (const number of numbers) {
  console.log(number);
}

// forEach
numbers.forEach((number) => {
  console.log(number);
});
```
