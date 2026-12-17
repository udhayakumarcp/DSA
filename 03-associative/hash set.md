# Hash Set

A **hash set** stores a collection of **unique values**. It has no keys and no duplicates, so its main job is answering one question quickly: *is this value in the set?*

---

## JavaScript Example

JavaScript provides the built-in `Set` class.

```javascript
const visitors = new Set();

visitors.add("Arun");
visitors.add("Bala");
visitors.add("Arun"); // duplicate, ignored

console.log(visitors.size);        // 2
console.log(visitors.has("Bala")); // true

visitors.delete("Bala");
console.log(visitors.has("Bala")); // false
```

---

## Visual Representation

```
{ "Arun", "Bala", "Kumar" }

Adding "Arun" again changes nothing: every value appears once.
```

---

## Time Complexity

| Operation | Average Time Complexity |
| --------- | ----------------------- |
| Add       | **O(1)**                |
| Has       | **O(1)**                |
| Delete    | **O(1)**                |

---

## Real-World Applications

- 🚫 **Removing duplicates:** keep only the unique values in a list.
- 👥 **Tracking visitors:** check whether a user has already been seen today.
- 🔎 **Membership checks:** test quickly whether a value is allowed or blocked.
- 🧭 **Visited nodes:** remember which nodes a graph search has already explored.

---

## ⚠️ Important

A hash set doesn't keep items in any particular order, and it can't store the same value twice. If you need order or duplicates, use an array instead.
