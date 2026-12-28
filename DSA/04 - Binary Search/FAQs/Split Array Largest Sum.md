# [Split Array Largest Sum](https://leetcode.com/problems/split-array-largest-sum/)

## Approach: Binary Search on Answer + Greedy

### Intuition

We need to split the array into exactly `k` non-empty contiguous subarrays such that the largest subarray sum is minimized.

Instead of trying every possible split, we use Binary Search on the maximum allowed subarray sum.

For a given `mid`, we use a greedy approach to check whether the array can be split into **at most `k` subarrays**, with each subarray sum not exceeding `mid`.

### Algorithm

1. Initialize the binary search range:
   - `low` = Maximum element in the array (minimum possible answer).
   - `high` = Sum of all elements (maximum possible answer).

2. Calculate `mid` as the maximum allowed sum for each subarray.

3. Use `canSplit()` to check whether the array can be divided within this limit:
   - Start with one subarray and `cursum = 0`.
   - Traverse the array.
   - If adding the current element exceeds `mid`, start a new subarray.
   - Otherwise, add the element to the current subarray.
   - If the number of subarrays exceeds `k`, return `false`.

4. If splitting is possible (`subarrays <= k`):
   - Store `mid` as the answer.
   - Try to minimize the maximum sum by searching the left half: `high = mid - 1`.

5. If splitting is not possible:
   - Increase the allowed maximum sum: `low = mid + 1`.

6. Return the minimum feasible maximum sum.

### C++ Solution

```cpp
class Solution {
public:
    bool canSplit(vector<int>& nums, int k, int mid) {
        int cursum = 0;
        int subarrays = 1;

        for(int x : nums) {
            if(x + cursum > mid) {
                subarrays++;
                cursum = x;

                if(subarrays > k) return false;
            }
            else {
                cursum += x;
            }
        }

        return subarrays <= k;
    }

    int splitArray(vector<int>& nums, int k) {
        int l = *max_element(nums.begin(), nums.end());
        int h = accumulate(nums.begin(), nums.end(), 0);

        int ans = h;

        while(l <= h) {
            int mid = l + (h - l) / 2;

            if(canSplit(nums, k, mid)) {
                ans = mid;
                h = mid - 1;
            }
            else {
                l = mid + 1;
            }
        }

        return ans;
    }
};
```

### Complexity Analysis

Let:
- `n` = Number of elements.
- `sum` = Sum of all elements.
- `max` = Maximum element.

**Time Complexity:** `O(n * log(sum - max + 1))`

- Binary Search takes `O(log(sum - max + 1))`.
- Each feasibility check takes `O(n)`.

**Space Complexity:** `O(1)` — Only constant extra space is used.

### Key Observations

- The minimum possible answer is the maximum element because every element must belong to some subarray.
- The maximum possible answer is the sum of all elements because the entire array can be one subarray.
- Greedy allocation minimizes the number of subarrays needed for a given maximum sum.
- We check `subarrays <= k` instead of `subarrays == k` because a valid subarray can be further divided into smaller non-empty subarrays without increasing its sum.
- If more than `k` subarrays are required, the current maximum sum is too small.
- If at most `k` subarrays are required, we try a smaller maximum sum.

**Pattern:** Binary Search on Answer + Greedy Feasibility Check.
