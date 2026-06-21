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

// ============================================================
//  Queue - Basic Implementation in Java
//  Data Structure: Array-based Queue
// ============================================================

public class QueueImplementation {

    // -------------------------------------------------------
    // FIELDS (Instance Variables)
    // -------------------------------------------------------
    private int[] data;       // Array to store queue elements
    private int front;        // Points to the front element
    private int rear;         // Points to the last element
    private int size;         // Current number of elements
    private int capacity;     // Maximum capacity of the queue

    // -------------------------------------------------------
    // CONSTRUCTOR
    // QueueImplementation(int capacity)
    //   - Initializes the queue with a fixed capacity
    //   - Sets front = 0, rear = -1, size = 0
    // -------------------------------------------------------
    public QueueImplementation(int capacity) {
        this.capacity = capacity;
        this.data     = new int[capacity];
        this.front    = 0;
        this.rear     = -1;
        this.size     = 0;
    }

    // -------------------------------------------------------
    // METHOD: enqueue(int value)
    //   - Adds an element to the REAR of the queue
    //   - Time Complexity: O(1)
    // -------------------------------------------------------
    public void enqueue(int value) {
        if (isFull()) {
            System.out.println("Queue is FULL! Cannot enqueue " + value);
            return;
        }
        rear = (rear + 1) % capacity;   // Circular increment
        data[rear] = value;
        size++;
        System.out.println("Enqueued: " + value);
    }

    // -------------------------------------------------------
    // METHOD: dequeue()
    //   - Removes and returns the element from the FRONT
    //   - Time Complexity: O(1)
    // -------------------------------------------------------
    public int dequeue() {
        if (isEmpty()) {
            System.out.println("Queue is EMPTY! Cannot dequeue.");
            return -1;
        }
        int removed = data[front];
        front = (front + 1) % capacity;  // Circular increment
        size--;
        System.out.println("Dequeued: " + removed);
        return removed;
    }

    // -------------------------------------------------------
    // METHOD: peek()
    //   - Returns the FRONT element WITHOUT removing it
    //   - Time Complexity: O(1)
    // -------------------------------------------------------
    public int peek() {
        if (isEmpty()) {
            System.out.println("Queue is EMPTY!");
            return -1;
        }
        return data[front];
    }

    // -------------------------------------------------------
    // METHOD: isEmpty()
    //   - Returns true if the queue has no elements
    //   - Time Complexity: O(1)
    // -------------------------------------------------------
    public boolean isEmpty() {
        return size == 0;
    }

    // -------------------------------------------------------
    // METHOD: isFull()
    //   - Returns true if the queue has reached max capacity
    //   - Time Complexity: O(1)
    // -------------------------------------------------------
    public boolean isFull() {
        return size == capacity;
    }

    // -------------------------------------------------------
    // METHOD: getSize()
    //   - Returns the current number of elements
    //   - Time Complexity: O(1)
    // -------------------------------------------------------
    public int getSize() {
        return size;
    }

    // -------------------------------------------------------
    // METHOD: display()
    //   - Prints all elements from front to rear
    //   - Time Complexity: O(n)
    // -------------------------------------------------------
    public void display() {
        if (isEmpty()) {
            System.out.println("Queue is EMPTY!");
            return;
        }
        System.out.print("Queue (front -> rear): ");
        for (int i = 0; i < size; i++) {
            System.out.print(data[(front + i) % capacity] + " ");
        }
        System.out.println();
    }

    // -------------------------------------------------------
    // MAIN METHOD - Driver Code
    // -------------------------------------------------------
    public static void main(String[] args) {

        System.out.println("===== Queue Basic Operations =====\n");

        QueueImplementation q = new QueueImplementation(5);

        // Enqueue elements
        q.enqueue(10);
        q.enqueue(20);
        q.enqueue(30);
        q.enqueue(40);
        q.enqueue(50);

        q.display();

        // Peek at front
        System.out.println("Front element (peek): " + q.peek());

        // Dequeue
        q.dequeue();
        q.dequeue();
        q.display();

        // Size check
        System.out.println("Current size: " + q.getSize());

        // Try overflow
        q.enqueue(60);
        q.enqueue(70);
        q.enqueue(80); // This will overflow

        q.display();
    }
}

/*
OUTPUT:
===== Queue Basic Operations =====
Enqueued: 10
Enqueued: 20
Enqueued: 30
Enqueued: 40
Enqueued: 50
Queue (front -> rear): 10 20 30 40 50
Front element (peek): 10
Dequeued: 10
Dequeued: 20
Queue (front -> rear): 30 40 50
Current size: 3
Enqueued: 60
Enqueued: 70
Queue is FULL! Cannot enqueue 80
Queue (front -> rear): 30 40 50 60 70
*/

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
