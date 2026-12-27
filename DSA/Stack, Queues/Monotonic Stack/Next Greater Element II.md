# [Next Greater Element II](https://leetcode.com/problems/next-greater-element-ii/)

## Approach: Monotonic Decreasing Stack + Circular Array (Right to Left)

### Intuition

- Since the array is circular, the next greater element of an element can also exist at the beginning of the array.
- Traverse the array twice to simulate circular traversal.
- Use a monotonic decreasing stack to find the next greater element.
- Traverse from `2 * n - 1` to `0` and use `i % n` to access elements circularly.
- Remove all elements from the stack that are smaller than or equal to the current element.
- If the stack is not empty, its top element is the next greater element.
- Otherwise, the answer remains `-1`.

### Algorithm

1. Initialize an answer vector of size `n` with all elements set to `-1`.
2. Initialize an empty stack.
3. Traverse from `2 * n - 1` down to `0`.
4. Access the current element using `nums[i % n]`.
5. Pop elements from the stack while `st.top() <= nums[i % n]`.
6. If the stack is not empty, update `ans[i % n] = st.top()`.
7. Push the current element onto the stack.
8. Return the answer vector.

### Code
```cpp
class Solution {
public:
    vector<int> nextGreaterElements(vector<int>& nums) {
        int n = nums.size();
        vector<int> ans(n, -1);

        stack<int> st;
        for(int i = 2 * n - 1; i >= 0; i--) {
            while(!st.empty() && nums[i % n] >= st.top()) {
                st.pop();
            }

            if(!st.empty()) {
                ans[i % n] = st.top();
            }

            st.push(nums[i % n]);
        }

        return ans;
    }
};
```

### Complexity Analysis

- **Time Complexity:** O(n) — Although we traverse the array twice, each element is pushed and popped from the stack at most twice.
- **Space Complexity:** O(n) — The answer vector and stack require O(n) space.

### Key Concepts

- **Next Greater Element:** Find the first greater element to the right of the current element.
- **Circular Array:** After reaching the last element, traversal continues from the beginning.
- **Modulo Operator (`%`):** `i % n` helps access elements circularly.
- **Monotonic Stack:** Maintains elements in decreasing order.
- **Reverse Traversal:** Helps find the next greater element efficiently.
- **Two Traversals:** `2 * n` iterations simulate circular traversal without modifying the original array.
