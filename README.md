# 📦 Queue — Data Structure Complete Guide

> **FIFO** — First In, First Out

---

## 📌 What is a Queue?

A **Queue** is a linear data structure that follows the **FIFO** principle:
- The element inserted **first** is removed **first**
- Think of it like a real-life queue / line at a ticket counter

```
ENQUEUE →  [ 10 | 20 | 30 | 40 ]  → DEQUEUE
            REAR               FRONT
```

---

## 🧱 Constructor

### Java
```java
QueueImplementation q = new QueueImplementation(5);
// Parameters:
//   capacity (int) → maximum number of elements the queue can hold
// Initializes:
//   front = 0, rear = -1, size = 0
```

### Python
```python
q = Queue(capacity=5)
# Parameters:
#   capacity (int or None) → max size; None means unlimited
# Initializes:
#   self.data = []  (empty list)
```

---

## ⚙️ Methods / Functions

| Method | Description | Time Complexity | Space Complexity |
|--------|-------------|-----------------|-----------------|
| `enqueue(value)` | Add element to REAR | O(1) | O(1) |
| `dequeue()` | Remove element from FRONT | O(1) | O(1) |
| `peek()` | View FRONT element without removing | O(1) | O(1) |
| `isEmpty()` | Check if queue has no elements | O(1) | O(1) |
| `isFull()` | Check if queue is at max capacity | O(1) | O(1) |
| `getSize()` | Return number of elements | O(1) | O(1) |
| `display()` | Print all elements front → rear | O(n) | O(1) |

---

### 🔹 enqueue(value)
Adds an element at the **rear** (end) of the queue.

```java
// Java
q.enqueue(10);  // Queue: [10]
q.enqueue(20);  // Queue: [10, 20]
q.enqueue(30);  // Queue: [10, 20, 30]
```
```python
# Python
q.enqueue(10)   # Queue: [10]
q.enqueue(20)   # Queue: [10, 20]
```

---

### 🔹 dequeue()
Removes and returns the element from the **front** of the queue.

```java
// Java
q.dequeue();    // Removes 10 → Queue: [20, 30]
```
```python
# Python
q.dequeue()     # Removes 10 → Queue: [20]
```

---

### 🔹 peek()
Returns the **front element** without removing it.

```java
// Java
int front = q.peek();  // Returns 20 (queue unchanged)
```
```python
# Python
front = q.peek()       # Returns 20 (queue unchanged)
```

---

### 🔹 isEmpty() / is_empty()
Returns `true` if the queue contains no elements.

```java
q.isEmpty();   // false (has elements)
```
```python
q.is_empty()   # False
```

---

### 🔹 isFull() / is_full()
Returns `true` if the queue has reached its maximum capacity.

```java
q.isFull();    // true if size == capacity
```

---

### 🔹 getSize() / size()
Returns the number of elements currently in the queue.

```java
q.getSize();   // e.g., 3
```
```python
q.size()       # e.g., 3
```

---

### 🔹 display()
Prints all elements from front to rear.

```
Queue (front -> rear): 20 30 40
```

---

## 🗂️ Types of Queue

### 1️⃣ Simple Queue (Linear Queue)
- Basic FIFO queue
- Elements inserted at rear, removed from front
- **Drawback:** wasted space after dequeuing

```
→ [10] [20] [30] [40] →
  REAR              FRONT
```

---

### 2️⃣ Circular Queue
- Rear connects back to front (circular)
- Solves the wasted space problem of simple queue
- `rear = (rear + 1) % capacity`

```
     ┌──────────────┐
     ↓              │
  [10] [20] [30] [40]
```

---

### 3️⃣ Double-Ended Queue (Deque)
- Insertion and deletion from **both ends**
- Two variants:
  - **Input-restricted Deque** → insert only at rear
  - **Output-restricted Deque** → delete only from front

```
← INSERT / DELETE   [10][20][30]   INSERT / DELETE →
```

---

### 4️⃣ Priority Queue
- Each element has a **priority**
- Element with highest priority is served first
- Not strictly FIFO

```
Priority:  HIGH → [URGENT][NORMAL][LOW] → served in priority order
```

---

### 5️⃣ Blocking Queue (used in multithreading)
- Thread waits if queue is empty (on dequeue)
- Thread waits if queue is full (on enqueue)
- Used in **producer-consumer** problems

---

## 🏗️ Internal Working (Array-based)

```
Initial:   front=0, rear=-1, size=0
           [ _ | _ | _ | _ | _ ]

After enqueue(10,20,30):
           front=0, rear=2, size=3
           [10 | 20 | 30 | _ | _ ]
            ↑                  ↑
           front              rear

After dequeue():
           front=1, rear=2, size=2
           [__ | 20 | 30 | _ | _ ]
                 ↑
                front
```

---

## 📦 Built-in Queue in Java & Python

### Java — using `java.util.Queue`
```java
import java.util.LinkedList;
import java.util.Queue;

Queue<Integer> q = new LinkedList<>();
q.offer(10);          // enqueue
q.poll();             // dequeue
q.peek();             // front element
q.isEmpty();          // check empty
q.size();             // size
```

### Python — using `collections.deque`
```python
from collections import deque

q = deque()
q.append(10)          # enqueue
q.popleft()           # dequeue
q[0]                  # peek (front)
len(q) == 0           # check empty
len(q)                # size
```

---

## 📁 Files in this folder

| File | Description |
|------|-------------|
| `QueueImplementation.java` | Java queue with all methods explained |
| `queue_implementation.py` | Python queue (list + deque based) |
| `README.md` | This guide |
| `PROBLEMS.md` | Basic + Medium problems solved using Queue |

---

## ⚡ Quick Complexity Summary

| Operation | Array Queue | Linked List Queue | Deque (Python) |
|-----------|-------------|-------------------|----------------|
| Enqueue   | O(1)        | O(1)              | O(1)           |
| Dequeue   | O(1)*       | O(1)              | O(1)           |
| Peek      | O(1)        | O(1)              | O(1)           |
| Search    | O(n)        | O(n)              | O(n)           |
| Space     | O(n)        | O(n)              | O(n)           |

*Circular array avoids shifting

---

## 🌍 Real-World Uses of Queue

- 🖨️ **Printer spooling** — print jobs processed in order
- 🌐 **Web server requests** — HTTP requests handled FIFO
- 🎮 **Game event handling** — events processed in order
- 📡 **CPU scheduling** — Round Robin uses circular queue
- 📬 **Message queues** — Kafka, RabbitMQ
- 🔍 **BFS (Graph traversal)** — level-by-level traversal
