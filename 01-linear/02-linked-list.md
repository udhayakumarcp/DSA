# Linked List

A **linked list** consists of **nodes**. Each node stores **data** and a **reference** to another node.

---

## Visual Representation

```
┌────────┬──────┐    ┌────────┬──────┐    ┌────────┬──────┐    ┌────────┬──────┐
│   10   │ ●──┼──▶ │   20   │ ●──┼──▶ │   30   │ ●──┼──▶ │   40   │ NULL │
└────────┴──────┘    └────────┴──────┘    └────────┴──────┘    └────────┴──────┘
   data   next          data   next          data   next          data   next
```

| Part   | Meaning                                  |
| ------ | ---------------------------------------- |
| `data` | The value stored in the node             |
| `next` | Reference to the next node (or `NULL`)   |

---

## Example

```javascript
class Node {
  constructor(data) {
    this.data = data;
    this.next = null;
  }
}

const first = new Node(10);
const second = new Node(20);

first.next = second;
```

---

## ⚠️ Important

Unlike arrays, **linked lists don't provide direct access by index**. To reach the third node, you must start at the head and follow `next` references one by one.
