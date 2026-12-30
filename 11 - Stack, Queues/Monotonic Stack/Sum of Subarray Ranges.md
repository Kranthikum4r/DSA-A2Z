# [Sum of Subarray Ranges](https://leetcode.com/problems/sum-of-subarray-ranges/)

## Approach: Monotonic Stack (Contribution Technique)

### Intuition

The **range of a subarray** is the difference between its maximum and minimum elements.

**Range = Maximum - Minimum**

Therefore, the sum of all subarray ranges can be calculated as:

**Answer = Sum of Subarray Maximums - Sum of Subarray Minimums**

Instead of generating every possible subarray, we calculate how many subarrays have each element as their minimum and maximum using monotonic stacks.

**Contribution of an element:**

`Contribution = nums[i] * left[i] * right[i]`

Where:
- `left[i]` = Number of choices for the starting index.
- `right[i]` = Number of choices for the ending index.

### Algorithm

**1. Calculate the sum of subarray minimums**

- Find the Previous Smaller Element (PSE) using a monotonic increasing stack.
  - Pop while `nums[st.top()] >= nums[i]`.
- Find the Next Smaller Element (NSE).
  - Pop while `nums[st.top()] > nums[i]`.
- Calculate the contribution of every element:

`minsum += nums[i] * left[i] * right[i]`

**2. Calculate the sum of subarray maximums**

- Find the Previous Greater Element (PGE) using a monotonic decreasing stack.
  - Pop while `nums[st.top()] <= nums[i]`.
- Find the Next Greater Element (NGE).
  - Pop while `nums[st.top()] < nums[i]`.
- Calculate the contribution of every element:

`maxsum += nums[i] * left[i] * right[i]`

**3. Calculate the final answer**

`Answer = maxsum - minsum`

### Code

```cpp
class Solution {
public:
    // sum(max - min) = sum(max) - sum(min)
    // Contribution = arr[i] * (i-PSE) * (NSE-i) -> minimums sum
    // Contribution = arr[i] * (i-PGE) * (NGE-i) -> maximums sum

    // First practice -> 907. Sum of Subarray Minimums
    long long subArrayRanges(vector<int>& nums) {
        int n = nums.size();

        vector<int> left(n), right(n);
        stack<int> st; // store indices

        // For sum of minimums

        // PSE
        for(int i = 0; i < n; i++) {
            while(!st.empty() && nums[st.top()] >= nums[i]) {
                st.pop();
            }

            left[i] = st.empty() ? i + 1 : i - st.top();

            st.push(i);
        }

        while(!st.empty()) st.pop();

        // NSE
        for(int i = n - 1; i >= 0; i--) {
            while(!st.empty() && nums[st.top()] > nums[i]) {
                st.pop();
            }

            right[i] = st.empty() ? n - i : st.top() - i;

            st.push(i);
        }

        long long minsum = 0;

        for(int i = 0; i < n; i++) {
            long long contribution =
                1LL * nums[i] * left[i] * right[i];

            minsum += contribution;
        }

        while(!st.empty()) st.pop();

        left.assign(n, 0);
        right.assign(n, 0);

        // For sum of maximums

        // PGE
        for(int i = 0; i < n; i++) {
            while(!st.empty() && nums[st.top()] <= nums[i]) {
                st.pop();
            }

            left[i] = st.empty() ? i + 1 : i - st.top();

            st.push(i);
        }

        while(!st.empty()) st.pop();

        // NGE
        for(int i = n - 1; i >= 0; i--) {
            while(!st.empty() && nums[st.top()] < nums[i]) {
                st.pop();
            }

            right[i] = st.empty() ? n - i : st.top() - i;

            st.push(i);
        }

        long long maxsum = 0;

        for(int i = 0; i < n; i++) {
            long long contribution =
                1LL * nums[i] * left[i] * right[i];

            maxsum += contribution;
        }

        return maxsum - minsum;
    }
};
```

### Complexity Analysis

Let `n` be the number of elements in the array.

- **Time Complexity: O(n)**

  - Finding PSE and NSE takes O(n).
  - Finding PGE and NGE takes O(n).
  - Calculating minimum and maximum contributions takes O(n).
  - Each element is pushed and popped from the stack at most once per traversal.

- **Space Complexity: O(n)**

  - `left[]` and `right[]` arrays require O(n) space.
  - The monotonic stack requires O(n) space.

### Key Concepts

- Monotonic Increasing Stack
- Monotonic Decreasing Stack
- Previous Smaller Element (PSE)
- Next Smaller Element (NSE)
- Previous Greater Element (PGE)
- Next Greater Element (NGE)
- Contribution Technique
- Handling Duplicate Elements

**Important: Handling duplicates**

Notice the different comparison operators used in the stack conditions:

| Purpose | Previous element | Next element |
|---|---|---|
| Minimums | `>=` | `>` |
| Maximums | `<=` | `<` |

Using asymmetric comparisons ensures that duplicate elements are not counted multiple times when calculating their contributions.