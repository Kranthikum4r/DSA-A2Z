# [Max Consecutive Ones III](https://leetcode.com/problems/max-consecutive-ones-iii/)

## Approach: Sliding Window + Two Pointers

### Intuition
- Use two pointers, `left` and `right`, to maintain a sliding window.
- Keep track of the number of zeroes in the current window.
- Expand the window by moving `right`.
- If the number of zeroes exceeds `k`, shrink the window from the left until zeroes become less than or equal to `k`.
- Update the maximum window length at each step.

### Code
```cpp
class Solution {
public:
    int longestOnes(vector<int>& nums, int k) {
        // zeroes <= k
        int n = nums.size();

        int zeroes = 0;
        int left = 0;

        int maxlen = 0;
        for(int right = 0; right < n; right++) {
            if(nums[right] == 0) zeroes++;

            while(zeroes > k) {
                if(nums[left] == 0) zeroes--;
                left++;
            }

            maxlen = max(maxlen, right - left + 1);
        }

        return maxlen;
    }
};
```

### Complexity Analysis
- **Time Complexity:** \(O(n)\) — Each element is visited at most twice.
- **Space Complexity:** \(O(1)\) — Only a few variables are used.

### Key Concept
**Sliding Window:** Maintain a window containing at most `k` zeroes. Shrink the window whenever the number of zeroes exceeds `k` and track the maximum valid window length.
