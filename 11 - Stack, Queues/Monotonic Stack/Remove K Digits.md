# [Remove K Digits](https://leetcode.com/problems/remove-k-digits/)

## Approach 1: Monotonic Increasing Stack

### Intuition

We need to remove exactly `k` digits from the given number so that the resulting number is as small as possible.

To achieve this, we use a **monotonic increasing stack**.

- Traverse the number from left to right.
- If the current digit is smaller than the stack's top digit, removing the top digit can help produce a smaller number.
- Keep removing digits while:
  - The stack is not empty.
  - `k > 0`.
  - `st.top() > c`.
- Push the current digit into the stack.

After traversing the entire number, if `k` is still greater than zero, remove digits from the end because the remaining number is in increasing order.

Finally:
- Reverse the stack contents to get the correct order.
- Remove leading zeros.
- If the resulting string is empty, return `"0"`.

### Algorithm

1. If `k >= num.length()`, return `"0"`.
2. Create a character stack.
3. Traverse every digit in the string:
   - While the stack is not empty, `k > 0`, and the top digit is greater than the current digit, pop the stack and decrement `k`.
   - Push the current digit.
4. If `k` is still greater than zero, remove the remaining digits from the stack's end.
5. Convert the stack into a string and reverse it.
6. Remove leading zeros.
7. Return `"0"` if the resulting string is empty; otherwise, return the answer.

### Code

```cpp
class Solution {
public:
    string removeKdigits(string num, int k) {
        int n = num.length();
        if(k >= n) return "0";

        stack<char> st;

        for(char c : num) {
            while(!st.empty() && k > 0 && st.top() > c) {
                st.pop();
                k--;
            }
            st.push(c);
        }

        while(k > 0 && !st.empty()) {
            st.pop();
            k--;
        }

        string ans = "";

        while(!st.empty()) {
            ans.push_back(st.top());
            st.pop();
        }

        reverse(ans.begin(), ans.end());

        int idx = 0;

        while(idx < (int)ans.size() && ans[idx] == '0') {
            idx++;
        }

        ans = ans.substr(idx);

        return ans.empty() ? "0" : ans;
    }
};
```

### Complexity Analysis

Let `n` be the length of the input string.

- **Time Complexity: O(n)**
  - Traversing the string takes O(n).
  - Every digit is pushed and popped at most once.
  - Reversing and removing leading zeros takes O(n).

- **Space Complexity: O(n)**
  - The stack stores at most `n` digits.
  - The answer string requires O(n) space.

### Key Concepts

- Monotonic Increasing Stack
- Greedy Algorithm
- String Manipulation
- Removing Leading Zeros

---

## Approach 2: Monotonic Stack Using the Input String

### Intuition

Instead of using an additional stack, we can use the input string itself to simulate a stack.

Maintain a variable `top` to represent the index of the current stack's top element.

- Initially, `top = -1`, meaning the stack is empty.
- When a digit needs to be removed, decrement `top`.
- When a digit needs to be inserted, increment `top` and store the digit at `num[top]`.

This avoids using an additional stack and makes the implementation more space-efficient.

We also remove leading zeros while inserting digits:

`if(top >= 0 || c != '0')`

This condition ensures:
- If the stack already contains a digit, insert the current digit.
- If the stack is empty, insert only when the current digit is not `'0'`.

After processing all digits, if `k` is still greater than zero, remove the remaining digits from the end using `resize()`.

### Algorithm

1. Initialize `top = -1`.
2. Traverse every character in `num`:
   - While `top >= 0`, `k > 0`, and `num[top] > c`, decrement `top` and `k`.
   - Insert the current digit if `top >= 0` or the current digit is not `'0'`.
3. If the remaining number of digits is less than or equal to `k`, return `"0"`.
4. Use `resize(top + 1 - k)` to remove the remaining `k` digits from the end.
5. Return the resulting string.

### Code

```cpp
class Solution {
public:
    string removeKdigits(string num, int k) {
        int top = -1;

        for(char c : num) {
            while(top >= 0 && k > 0 && num[top] > c) {
                top--;
                k--;
            }

            if(top >= 0 || c != '0') {
                num[++top] = c;
            }
        }

        if(top + 1 <= k) {
            // If remaining removals >= remaining digits
            return "0";
        }

        // Remove leftover digits from the end
        num.resize(top + 1 - k);

        return num;
    }
};
```

### Complexity Analysis

Let `n` be the length of the input string.

- **Time Complexity: O(n)**
  - Each digit is processed once.
  - Each digit is removed at most once.
  - `resize()` takes at most O(n) time.

- **Space Complexity: O(1) Auxiliary Space**
  - The input string itself is used as the stack.
  - No additional stack or array is required.

### Key Concepts

- Monotonic Increasing Stack
- Greedy Algorithm
- In-place Stack Simulation
- Two-Pointer Technique
- String Resizing

---

## Comparison of Both Approaches

| Feature | Approach 1 | Approach 2 |
|---|---|---|
| Stack implementation | `stack<char>` | Input string |
| Extra space | O(n) | O(1) auxiliary |
| Time complexity | O(n) | O(n) |
| Leading zeros | Removed separately | Skipped during insertion |
| Remaining removals | Pop from stack | Use `resize()` |

**Important observation:**

If `k` remains after traversing the entire string, the remaining digits are already in non-decreasing order. Therefore, removing digits from the end produces the smallest possible number.