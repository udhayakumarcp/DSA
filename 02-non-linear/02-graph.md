# Graph

A **graph** is a non-linear data structure made of **vertices** (also called nodes) connected by **edges**. Unlike a tree, a graph has no required root and can contain cycles, and a vertex can connect to any number of others.

> 🗺️ Think of a map: cities are vertices, and roads between them are edges.

---

## Visual Representation

```
      A ─── B
      │   ╱ │
      │  ╱  │
      C ─── D ─── E
```

Vertices: `A, B, C, D, E`
Edges: `A-B, A-C, B-C, B-D, C-D, D-E`

---

## Time Complexity

| Operation            | Typical Time Complexity |
| -------------------- | ----------------------- |
| Add vertex           | **O(1)**                |
| Add edge             | **O(1)**                |
| Check edge exists    | **O(degree)** with an adjacency list |
| Traverse (BFS / DFS) | **O(V + E)**            |

> `V` is the number of vertices and `E` is the number of edges.

---

## Real-World Uses

- 🌐 **Social networks:** people are vertices, friendships are edges.
- 🚗 **Maps and navigation:** finding the shortest route between places.
- 📦 **Dependencies:** package managers and build tools order tasks by what depends on what.
- 🕸️ **The web:** pages link to other pages.

---

## ⚠️ Important

Graphs can contain cycles, so a traversal must track visited vertices. Without that, it can loop forever.
