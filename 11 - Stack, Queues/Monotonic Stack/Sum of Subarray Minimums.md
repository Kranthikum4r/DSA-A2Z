# [Sum of Subarray Minimums](https://leetcode.com/problems/sum-of-subarray-minimums/)

## Approach: Monotonic Stack + Contribution Technique

### Intuition

- Instead of generating all possible subarrays and finding their minimums, calculate how much each element contributes to the final answer.
- For every element `arr[i]`, find:
  - **Previous Smaller Element (PSE):** The nearest strictly smaller element on the left.
  - **Next Smaller Element (NSE):** The nearest smaller or equal element on the right.
- The number of subarrays in which `arr[i]` is the minimum is:

  `left[i] * right[i]`

- Where:
  - `left[i]` = Number of choices for the starting index.
  - `right[i]` = Number of choices for the ending index.
- Therefore, the contribution of each element is:

  `arr[i] * left[i] * right[i]`

- Sum the contributions of all elements and take modulo `1e9 + 7`.

### Algorithm

1. Initialize two arrays `left` and `right` to store the number of possible starting and ending positions.
2. **Find Previous Smaller Element (PSE):**
   - Traverse the array from left to right.
   - Pop elements from the stack while `arr[st.top()] >= arr[i]`.
   - If the stack is empty, set `left[i] = i + 1`.
   - Otherwise, set `left[i] = i - st.top()`.
   - Push the current index into the stack.
3. Clear the stack.
4. **Find Next Smaller or Equal Element (NSE):**
   - Traverse the array from right to left.
   - Pop elements while `arr[st.top()] > arr[i]`.
   - If the stack is empty, set `right[i] = n - i`.
   - Otherwise, set `right[i] = st.top() - i`.
   - Push the current index into the stack.
5. Calculate the contribution of each element:

   `contribution = arr[i] * left[i] * right[i]`

6. Add all contributions using modulo `1e9 + 7`.
7. Return the final answer.

### Code
```cpp
class Solution {
public:
    // Contribution = arr[i] * (i - PSE) * (NSE - i)

    int MOD = 1e9 + 7;

    int sumSubarrayMins(vector<int>& arr) {
        int n = arr.size();

        vector<int> left(n), right(n);
        // Number of subarrays in which each element is minimum

        stack<int> st;

        // Strictly smaller previous element (PSE)
        for(int i = 0; i < n; i++) {
            while(!st.empty() && arr[st.top()] >= arr[i]) {
                st.pop();
            }

            left[i] = st.empty() ? i + 1 : i - st.top();

            st.push(i);
        }

        while(!st.empty()) st.pop();

        // Next smaller or equal element (NSE)
        for(int i = n - 1; i >= 0; i--) {
            while(!st.empty() && arr[st.top()] > arr[i]) {
                st.pop();
            }

            right[i] = st.empty() ? n - i : st.top() - i;

            st.push(i);
        }

        long long ans = 0;

        for(int i = 0; i < n; i++) {
            long long contribution =
                (1LL * arr[i] * left[i] * right[i]) % MOD;

            ans = (ans + contribution) % MOD;
        }

        return ans;
    }
};
```

### Complexity Analysis

- **Time Complexity:** O(n) — Two traversals are performed, and every index is pushed and popped from the stack at most once.
- **Space Complexity:** O(n) — Two arrays and a monotonic stack are used.

### Key Concepts

- **Contribution Technique:** Calculate each element's contribution instead of processing every subarray individually.
- **Previous Smaller Element (PSE):** Find the nearest strictly smaller element on the left.
- **Next Smaller or Equal Element (NSE):** Find the nearest smaller or equal element on the right.
- **Monotonic Stack:** Efficiently find previous and next smaller elements.
- **Counting Subarrays:** Multiply the number of possible starting and ending positions.
- **Duplicate Handling:** Use `>=` on the left and `>` on the right to avoid double counting when duplicate minimum elements exist.
- **Modulo:** Use `1e9 + 7` to keep the result within the required range.

### Important: Handling Duplicates

For duplicate elements, we must use different comparison conditions on the two sides:

| Direction | Pop condition | Boundary |
|---|---|---|
| Left to Right | `arr[st.top()] >= arr[i]` | Strictly smaller |
| Right to Left | `arr[st.top()] > arr[i]` | Smaller or equal |

This ensures that every subarray is assigned exactly one minimum element, avoiding double counting.