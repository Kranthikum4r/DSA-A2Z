# [Implement Stack using Queues](https://leetcode.com/problems/implement-stack-using-queues/)

## Approach: Using Two Queues (Push Costly)

### Intuition

- Implement a stack using two queues, `q1` and `q2`.
- Since a queue follows FIFO and a stack follows LIFO, rearrange elements during the `push()` operation.
- Always maintain the most recently inserted element at the front of `q1`.
- This allows `pop()` and `top()` operations to work in O(1) time.

### Algorithm

1. **push(x):**
   - Insert the new element into `q2`.
   - Move all elements from `q1` into `q2`.
   - Swap `q1` and `q2`.
   - Now, the newest element is at the front of `q1`.

2. **pop():**
   - Store the front element of `q1`.
   - Remove it from `q1` and return it.

3. **top():**
   - Return the front element of `q1`.

4. **empty():**
   - Return `true` if `q1` is empty; otherwise, return `false`.

### Code
```cpp
class MyStack {
public:
    queue<int> q1;
    queue<int> q2;

    MyStack() {
        
    }

    void push(int x) {
        // Push to q2
        q2.push(x);

        // Move all elements from q1 to q2
        while(!q1.empty()) {
            q2.push(q1.front());
            q1.pop();
        }

        // Swap both queues
        swap(q1, q2);
    }

    int pop() {
        int val = q1.front();
        q1.pop();
        return val;
    }

    int top() {
        return q1.front();
    }

    bool empty() {
        return q1.empty();
    }
};
```

### Complexity Analysis

| Operation | Time Complexity |
|---|---|
| push() | O(n) |
| pop() | O(1) |
| top() | O(1) |
| empty() | O(1) |

- **Space Complexity:** O(n), where `n` is the number of elements in the stack.

### Key Concepts

- **Stack (LIFO):** Last In, First Out.
- **Queue (FIFO):** First In, First Out.
- **Push Costly:** Rearrange elements during insertion to maintain stack order.
- **Queue Swap:** Swap `q1` and `q2` after every push operation.
- **Optimization:** Keep the newest element at the front of `q1` so that `pop()` and `top()` take O(1) time.
