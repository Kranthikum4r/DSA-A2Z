# [Next Greater Element I](https://leetcode.com/problems/next-greater-element-i/)

## Approach: Monotonic Decreasing Stack + Hash Map (Right to Left)

### Intuition

- Find the Next Greater Element (NGE) for every element in `nums2`.
- Traverse `nums2` from right to left using a monotonic stack.
- Maintain a stack of elements in decreasing order.
- Remove all elements from the stack that are smaller than or equal to the current element because they cannot be its next greater element.
- If the stack is empty, the NGE is `-1`; otherwise, the top element is the NGE.
- Store each element's NGE in an unordered map.
- Finally, use the map to find the answers for elements in `nums1`.

### Algorithm

1. Initialize an empty stack and an unordered map.
2. Traverse `nums2` from right to left.
3. For each element:
   - Pop elements from the stack while `st.top() <= nums2[i]`.
   - If the stack is empty, store `-1` in the map.
   - Otherwise, store `st.top()` as the next greater element.
   - Push the current element onto the stack.
4. Traverse `nums1` and retrieve each element's NGE from the map.
5. Return the answer vector.

### Code
```cpp
class Solution {
public:
    vector<int> nextGreaterElement(vector<int>& nums1, vector<int>& nums2) {
        int n = nums2.size();
        stack<int> st;

        unordered_map<int, int> mp;

        for(int i = n - 1; i >= 0; i--) {
            while(!st.empty() && st.top() <= nums2[i]) {
                st.pop();
            }

            if(st.empty()) mp[nums2[i]] = -1;
            else mp[nums2[i]] = st.top();

            st.push(nums2[i]);
        }

        n = nums1.size();
        vector<int> ans(n);

        for(int i = 0; i < n; i++) {
            ans[i] = mp[nums1[i]];
        }

        return ans;
    }
};
```

### Complexity Analysis

- **Time Complexity:** O(n + m), where `n` is the size of `nums2` and `m` is the size of `nums1`. Each element is pushed and popped from the stack at most once, and map lookups take O(1) average time.
- **Space Complexity:** O(n) for the stack and unordered map.

### Key Concepts

- **Next Greater Element:** Find the first greater element to the right of the current element.
- **Monotonic Stack:** Maintain elements in decreasing order.
- **Right-to-Left Traversal:** Process elements from right to left to find their next greater elements.
- **Stack Elimination:** Remove smaller or equal elements because they cannot be the next greater element.
- **Hash Map:** Store the NGE of each element for efficient lookup.
- **Optimization:** Precompute answers for `nums2` and use them to answer queries from `nums1`.
