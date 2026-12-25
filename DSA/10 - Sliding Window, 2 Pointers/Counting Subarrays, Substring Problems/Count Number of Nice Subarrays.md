# [Count Number of Nice Subarrays](https://leetcode.com/problems/count-number-of-nice-subarrays/)

## Approach: Sliding Window (AtMost K)

### Intuition
- A nice subarray contains exactly `k` odd numbers.
- Instead of directly counting subarrays with exactly `k` odd numbers, use the **AtMost K** technique.
- Calculate:
  
  `Exactly K = AtMost(K) - AtMost(K - 1)`

### Algorithm
1. Create an `atMost()` function to count subarrays containing at most `k` odd numbers.
2. Use two pointers (`left` and `right`) to maintain a sliding window.
3. Expand the window by moving `right`.
4. If the current number is odd, increment the odd count.
5. If the odd count exceeds `k`, shrink the window from the left until it becomes valid.
6. Add `right - left + 1` to the answer because all subarrays ending at `right` and starting between `left` and `right` are valid.
7. Finally, return `atMost(k) - atMost(k - 1)`.

### Code
```cpp
class Solution {
public:
    int atMost(vector<int>& nums, int k) {
        int left = 0;
        int odd = 0;
        int ans = 0;

        for(int right = 0; right < nums.size(); right++) {

            if(nums[right] & 1)
                odd++;

            while(odd > k) {
                if(nums[left] & 1)
                    odd--;
                left++;
            }

            ans += right - left + 1;
        }

        return ans;
    }

    int numberOfSubarrays(vector<int>& nums, int k) {
        return atMost(nums, k) - atMost(nums, k - 1);
    }
};
```

### Complexity Analysis
- **Time Complexity:** `O(n)` — Each element is visited at most twice in each `atMost()` call.
- **Space Complexity:** `O(1)` — Only a few variables are used.
