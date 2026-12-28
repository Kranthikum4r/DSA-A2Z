# Queue Using Array

[GeeksforGeeks – Implement Queue using Array](https://www.geeksforgeeks.org/problems/implement-queue-using-array/1)

## Approach: Using Vector with Front and Rear Pointers

### Intuition

- Implement a queue using a vector of fixed capacity.
- Maintain two pointers: `front` and `rear`.
- `front` points to the first element, while `rear` points to the last element.
- Initially, set both pointers to `-1`, indicating an empty queue.
- Follow FIFO (First In, First Out) principle.
- Use `front` and `rear` to perform insertion and deletion operations.

### Algorithm

1. Initialize a vector of size `n` to store queue elements.
2. Set `capacity = n` and `front = rear = -1`.
3. **isEmpty():** Return `true` if `front == -1`.
4. **isFull():** Return `true` if `rear - front == capacity - 1`.
5. **enqueue(x):**
   - If the queue is not full, increment `rear` and insert `x`.
   - If the queue was empty, set `front = 0`.
6. **dequeue():**
   - If the queue is not empty, increment `front`.
   - If `front > rear`, reset both pointers to `-1`.
7. **getFront():** Return the element at `q[front]` if the queue is not empty; otherwise, return `-1`.
8. **getRear():** Return the element at `q[rear]` if the queue is not empty; otherwise, return `-1`.

### Code
```cpp
class myQueue {
public:
    vector<int> q;
    int capacity;
    int rear, front;

    myQueue(int n) {
        capacity = n;
        rear = front = -1;
        q.resize(n);
    }

    bool isEmpty() {
        return front == -1;
    }

    bool isFull() {
        return rear - front == capacity - 1;
    }

    void enqueue(int x) {
        if(!isFull()) {
            q[++rear] = x;
            if(front == -1) front = 0;
        }
    }

    void dequeue() {
        if(!isEmpty()) {
            front++;
            if(front > rear) {
                front = rear = -1;
            }
        }
    }

    int getFront() {
        if(!isEmpty()) {
            return q[front];
        }
        return -1;
    }

    int getRear() {
        if(!isEmpty()) {
            return q[rear];
        }
        return -1;
    }
};
```

### Complexity Analysis

- **Time Complexity:** O(1) for all operations.
- **Space Complexity:** O(n), where `n` is the capacity of the queue.

### Key Concepts

- **Queue (FIFO):** First In, First Out.
- **Front Pointer:** Tracks the first element in the queue.
- **Rear Pointer:** Tracks the last element in the queue.
- **Enqueue:** Inserts an element at the rear.
- **Dequeue:** Removes an element from the front.
- **Linear Queue:** Elements are inserted and removed in a linear order. Empty spaces created by dequeue operations cannot be reused until the queue becomes empty.
