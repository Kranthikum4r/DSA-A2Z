# [162. Find Peak Element](https://leetcode.com/problems/find-peak-element/)

## Approach: Binary Search

### Intuition

A peak element is an element that is strictly greater than its adjacent elements.

Instead of checking every element, we use Binary Search to find a peak in `O(log n)` time.

The key observation is based on the slope between `nums[mid]` and `nums[mid + 1]`.

- If `nums[mid] < nums[mid + 1]`, we are on an increasing slope. A peak must exist on the right side, so move `low = mid + 1`.
- Otherwise, we are on a decreasing slope or at a peak. A peak must exist at `mid` or somewhere on the left, so move `high = mid`.

### Algorithm

1. Initialize `low = 0` and `high = n - 1`.
2. Run Binary Search while `low < high`.
3. Calculate `mid = low + (high - low) / 2`.
4. Compare `nums[mid]` with `nums[mid + 1]`:
   - If `nums[mid] < nums[mid + 1]`, move right: `low = mid + 1`.
   - Otherwise, move left or retain mid: `high = mid`.
5. When `low == high`, only one candidate remains.
6. Return `low` as the peak index.

### C++ Solution

```cpp
class Solution {
public:
    int findPeakElement(vector<int>& nums) {
        int low = 0, high = nums.size() - 1;

        while(low < high) {
            int mid = low + (high - low) / 2;

            if(nums[mid] < nums[mid + 1]) {
                low = mid + 1;
            }
            else {
                high = mid;
            }
        }

        return low;
    }
};
```

### Complexity Analysis

- **Time Complexity:** `O(log n)` — Binary Search reduces the search space by half in every iteration.
- **Space Complexity:** `O(1)` — Only a constant amount of extra space is used.

### Key Observations

- We don't need to find the global maximum; any peak element is acceptable.
- If the slope is increasing, a peak must exist on the right.
- If the slope is decreasing, a peak must exist at `mid` or on the left.
- We use `while(low < high)` because we keep reducing the search space until only one candidate remains.
- `high = mid` instead of `high = mid - 1` because `mid` itself could be the peak.

**Pattern:** Binary Search on Answer / Slope-Based Binary Search.
