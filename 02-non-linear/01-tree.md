# Tree

A **tree** is a non-linear data structure that stores data in a **hierarchy**. It starts at a single top element called the **root**, and every other element has exactly one **parent**, with zero or more **children** below it.

> 🌳 Think of a folder structure: a root folder contains subfolders, which contain files.

---

## Visual Representation

```
            ┌────┐
            │ 50 │  ← root
            └─┬──┘
      ┌───────┴───────┐
   ┌──┴─┐          ┌──┴─┐
   │ 30 │          │ 70 │
   └─┬──┘          └─┬──┘
  ┌──┴──┐        ┌───┴──┐
┌─┴─┐ ┌─┴─┐    ┌─┴─┐  ┌─┴─┐
│ 20│ │ 40│    │ 60│  │ 80│  ← leaves
└───┘ └───┘    └───┘  └───┘
```

---

## Key Terms

| Term    | Meaning                                         |
| ------- | ----------------------------------------------- |
| Root    | The top node, with no parent                    |
| Parent  | A node that has one or more children            |
| Child   | A node directly below another node              |
| Leaf    | A node with no children                         |
| Height  | The number of edges on the longest path down    |

---

## Real-World Uses

- 📁 **File systems:** folders contain files and other folders.
- 🗂️ **Databases:** indexes are often stored as balanced trees.
- 🧩 **Parsers:** expressions and HTML documents are parsed into trees.
- 🔽 **Decision making:** each branch represents a choice.

---

## ⚠️ Important

The speed of a binary search tree depends on its **balance**. If values are inserted in sorted order, the tree becomes a chain and operations slow down to O(n). Self-balancing trees such as AVL and Red-Black trees prevent this.
