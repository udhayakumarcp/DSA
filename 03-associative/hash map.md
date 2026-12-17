# Hash Map

A **hash map** stores data as **key-value pairs**. Each key maps to exactly one value, so you can look up a value directly by its key.

---

## JavaScript Example

JavaScript provides the built-in `Map` class.

```javascript
const employees = new Map();

employees.set(101, "Arun");
employees.set(102, "Bala");
employees.set(103, "Kumar");

console.log(employees.get(102)); // Bala

employees.delete(103);
```

---

## Visual Representation

| Key | Value   |
| --- | ------- |
| 101 | Arun    |
| 102 | Bala    |
| 103 | Kumar   |

---

## Time Complexity

| Operation | Average Time Complexity |
| --------- | ----------------------- |
| Lookup    | **O(1)**                |
| Insert    | **O(1)**                |
| Delete    | **O(1)**                |

---

## Real-World Applications

- 🗄️ **Caching:** store results so they can be fetched by key.
- 🔢 **Counting occurrences:** map each item to how many times it appears.
- 👤 **Looking up users by ID:** find a user record directly from their ID.
- ⚙️ **Storing configuration data:** keep settings under named keys.
