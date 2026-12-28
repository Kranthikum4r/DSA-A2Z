# [Binary Subarrays With Sum](https://leetcode.com/problems/binary-subarrays-with-sum/)

## Approach: Sliding Window (AtMost K)

### Intuition
- We need to count the number of subarrays whose sum is exactly `goal`.
- Instead of directly counting subarrays with an exact sum, use the **AtMost K** technique.
- Formula:

  `Exactly K = AtMost(K) - AtMost(K - 1)`

### Algorithm
1. Create an `atMost()` function to count subarrays having a sum less than or equal to `goal`.
2. Maintain a sliding window using two pointers (`l` and `r`).
3. Expand the window by moving `r` and add the current element to `sum`.
4. If `sum > goal`, shrink the window from the left until the sum becomes valid.
5. Add `r - l + 1` to the answer because all subarrays ending at `r` and starting between `l` and `r` have a valid sum.
6. Return `atMost(goal) - atMost(goal - 1)` to get subarrays with exactly `goal`.

### Code
```cpp
class Solution {
public:
    long long atMost(vector<int>& nums, int goal) {
        if(goal < 0) return 0;
        
        long long ans = 0;
        long long sum = 0;
        int l = 0;

        for(int r = 0; r < nums.size(); r++) {
            sum += nums[r];

            while(sum > goal) {
                sum -= nums[l++];
            }

            ans += r - l + 1;
        }

        return ans;
    }

    int numSubarraysWithSum(vector<int>& nums, int goal) {
        return atMost(nums, goal) - atMost(nums, goal - 1);
    }
};
```

### Complexity Analysis
- **Time Complexity:** `O(n)` — Each element is visited at most twice in each `atMost()` call.
- **Space Complexity:** `O(1)` — Only a few variables are used.

### Important Note
- This sliding-window approach works because the array contains only binary values (`0` and `1`).
- Non-negative elements are important for maintaining the sliding-window sum property.
