# Implement Stack using Array

[GeeksforGeeks – Implement Stack using Array](https://www.geeksforgeeks.org/problems/implement-stack-using-array/1)

## Approach: Using Vector and Top Pointer

### Intuition

- Implement a stack using a vector with a fixed capacity.
- Maintain a `top` pointer to keep track of the top element.
- Initially, set `top = -1`, indicating that the stack is empty.
- Use `top` to perform all stack operations efficiently.
- Check for overflow before pushing and underflow before popping.

### Algorithm

1. Initialize a vector of size `n` to store stack elements.
2. Set `cap = n` and `top = -1`.
3. **isEmpty():** Return `true` if `top == -1`.
4. **isFull():** Return `true` if `top == cap - 1`.
5. **push(x):** If the stack is not full, increment `top` and insert `x` at `st[top]`.
6. **pop():** If the stack is not empty, decrement `top`.
7. **peek():** Return `st[top]` if the stack is not empty; otherwise, return `-1`.

### Code
```cpp
class myStack {
public:
    vector<int> st;
    int cap;
    int top;

    myStack(int n) {
        cap = n;
        st.resize(n);
        top = -1;
    }

    bool isEmpty() {
        return top == -1;
    }

    bool isFull() {
        return top == cap - 1;
    }

    void push(int x) {
        if(!isFull())
            st[++top] = x;
    }

    void pop() {
        if(!isEmpty())
            top--;
    }

    int peek() {
        if(!isEmpty()) return st[top];
        return -1;
    }
};
```

### Complexity Analysis

- **Time Complexity:** O(1) for all operations (`push`, `pop`, `peek`, `isEmpty`, and `isFull`).
- **Space Complexity:** O(n), where `n` is the capacity of the stack.

### Key Concepts

- **Stack (LIFO):** Last In, First Out.
- **Top Pointer:** Tracks the index of the topmost element.
- **Overflow:** Occurs when trying to push into a full stack.
- **Underflow:** Occurs when trying to pop from an empty stack.
- **Fixed Capacity:** The stack can store at most `n` elements.
