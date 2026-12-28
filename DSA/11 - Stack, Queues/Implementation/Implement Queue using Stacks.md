# [Implement Queue using Stacks](https://leetcode.com/problems/implement-queue-using-stacks/)

## Approach: Using Two Stacks (Push Costly? No, Pop/Peek Costly)

### Intuition

- Implement a queue using two stacks, `input` and `output`.
- Since a stack follows LIFO and a queue follows FIFO, use two stacks to maintain the correct order.
- `input` stores newly inserted elements.
- `output` stores elements in reverse order so that the oldest element is always at the top.
- Transfer elements from `input` to `output` only when `output` is empty.

### Algorithm

1. **push(x):**
   - Push the new element into the `input` stack.

2. **pop():**
   - If `output` is empty, transfer all elements from `input` to `output`.
   - Pop and return the top element from `output`.

3. **peek():**
   - If `output` is empty, transfer all elements from `input` to `output`.
   - Return the top element of `output`.

4. **empty():**
   - Return `true` if both `input` and `output` stacks are empty.

### Code
```cpp
class MyQueue {
public:
    stack<int> input, output;

    MyQueue() {
        
    }

    void push(int x) {
        input.push(x);
    }

    int pop() {
        if(output.empty()) {
            while(!input.empty()) {
                output.push(input.top());
                input.pop();
            }
        }

        int val = output.top();
        output.pop();
        return val;
    }

    int peek() {
        if(output.empty()) {
            while(!input.empty()) {
                output.push(input.top());
                input.pop();
            }
        }

        return output.top();
    }

    bool empty() {
        return input.empty() && output.empty();
    }
};
```

### Complexity Analysis

| Operation | Time Complexity |
|---|---|
| push() | O(1) |
| pop() | O(1) amortized |
| peek() | O(1) amortized |
| empty() | O(1) |

- **Space Complexity:** O(n), where `n` is the number of elements in the queue.

### Key Concepts

- **Queue (FIFO):** First In, First Out.
- **Stack (LIFO):** Last In, First Out.
- **Input Stack:** Stores newly inserted elements.
- **Output Stack:** Reverses the order of elements to maintain FIFO.
- **Lazy Transfer:** Transfer elements only when the output stack is empty.
- **Amortized Complexity:** Each element is pushed and popped from each stack at most once, making `pop()` and `peek()` O(1) amortized.

