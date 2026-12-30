# [Min Stack](https://leetcode.com/problems/min-stack/)

## Approach 1: Using Two Stacks

### Intuition

We need to implement a stack that supports `push()`, `pop()`, `top()`, and `getMin()` in O(1) time.

We use two stacks:

- `st` stores all the elements.
- `minSt` keeps track of the minimum elements.

Whenever we push a new value, we also push it into `minSt` if it is smaller than or equal to the current minimum.

When popping, if the top elements of both stacks are equal, we pop from both stacks.

This way, we can always get the minimum element directly from `minSt.top()`.

### Code

```cpp
class MinStack {
public:
    stack<int> st;
    stack<int> minSt;

    MinStack() {
        
    }

    void push(int val) {
        st.push(val);

        if(minSt.empty() || val <= minSt.top()) {
            minSt.push(val);
        }
    }

    void pop() {
        if(st.top() == minSt.top()) {
            minSt.pop();
        }

        st.pop();
    }

    int top() {
        return st.top();
    }

    int getMin() {
        return minSt.top();
    }
};
```

### Complexity Analysis

- **Time Complexity: O(1)** for all operations (`push`, `pop`, `top`, `getMin`).
- **Space Complexity: O(n)** because we use two stacks.

### Important Observation

We use `val <= minSt.top()` instead of just `<` to handle duplicate minimum values correctly.

For example, if we push `2, 2, 3`, both occurrences of `2` must be stored in the minimum stack.

---

## Approach 2: Using One Stack (Mathematical Encoding)

### Intuition

Instead of using two stacks, we can solve this using just one stack.

The idea is to store a special encoded value whenever we get a new minimum.

When `value < minimum`, we push:

`marker = 2 * value - previous minimum`

Then update:

`minimum = value`

The marker will always be smaller than the current minimum. So, whenever `st.top() < minimum`, we know that the top is an encoded value.

When we pop this marker, we restore the previous minimum using:

`previous minimum = 2 * current minimum - marker`

This helps us track the minimum without using an extra stack.

### Code

```cpp
class MinStack {
public:
    stack<long long> st;
    long long minimum = 0;

    MinStack() {
        
    }

    // marker = 2 * value - previous minimum
    void push(int value) {
        if(st.empty()) {
            st.push(value);
            minimum = value;
        }
        else if(value < minimum) {
            st.push(2LL * value - minimum);
            minimum = value;
        }
        else {
            st.push(value);
        }
    }

    // Restore previous minimum
    void pop() {
        if(st.top() < minimum) {
            minimum = 2LL * minimum - st.top();
        }

        st.pop();
    }

    int top() {
        return st.top() < minimum ? minimum : st.top();
    }

    int getMin() {
        return minimum;
    }
};
```

### Complexity Analysis

- **Time Complexity: O(1)** for all operations.
- **Space Complexity: O(n)** for the stack.

### Important Observations

- If `st.top() < minimum`, the top is a marker, not the actual value.
- `long long` is used because the encoded value can exceed the `int` range.
- We don't need an extra stack to store previous minimums.

---

## Comparison

| Feature | Approach 1 | Approach 2 |
|---|---|---|
| Stacks used | Two | One |
| Minimum tracking | Extra stack | Encoding |
| Time per operation | O(1) | O(1) |
| Space complexity | O(n) | O(n) |
| Implementation | Simple | Slightly tricky |

**My takeaway:** Approach 1 is easier to understand, while Approach 2 is a good way to learn how mathematical encoding can reduce extra space.