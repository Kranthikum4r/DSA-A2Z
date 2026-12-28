# [Subarrays with K Different Integers](https://leetcode.com/problems/subarrays-with-k-different-integers/)

## Approach: Sliding Window (AtMost K)

### Intuition
- We need to count subarrays containing exactly `k` distinct integers.
- Instead of directly counting subarrays with exactly `k` distinct integers, use the **AtMost K** technique.
- Formula:

  `Exactly K = AtMost(K) - AtMost(K - 1)`

### Algorithm
1. Create an `atMostK()` function to count subarrays containing at most `k` distinct integers.
2. Use an `unordered_map` to maintain the frequency of elements in the current window.
3. Expand the window by moving `right` and update the frequency.
4. If the number of distinct elements (`freq.size()`) exceeds `k`, shrink the window from the left.
5. Decrease the frequency of `nums[left]` and erase it from the map when its frequency becomes zero.
6. Add `right - left + 1` to the answer because all subarrays ending at `right` and starting between `left` and `right` have at most `k` distinct integers.
7. Return `atMostK(k) - atMostK(k - 1)` to get subarrays with exactly `k` distinct integers.

### Code
```cpp
class Solution {
public:
    int atMostK(vector<int>& nums, int k) {
        int n = nums.size();
        
        unordered_map<int, int> freq;

        int ans = 0;
        int left = 0;

        for(int right = 0; right < n; right++) {
            freq[nums[right]]++;

            while(freq.size() > k) {
                freq[nums[left]]--;

                if(freq[nums[left]] == 0)
                    freq.erase(nums[left]);

                left++;
            }

            ans += (right - left + 1);
        }

        return ans;
    }

    int subarraysWithKDistinct(vector<int>& nums, int k) {
        return atMostK(nums, k) - atMostK(nums, k - 1);
    }
};
```

### Complexity Analysis
- **Time Complexity:** `O(n)` average — Each element is added and removed from the sliding window at most once. Hash map operations take `O(1)` average time.
- **Space Complexity:** `O(k)` — The frequency map stores at most `k` distinct elements in the valid window.

### Important Note
- `freq.size()` gives the number of distinct elements in the current window.
- Always erase an element when its frequency becomes zero.
- The AtMost technique is useful for converting an **exactly K distinct** subarray problem into two simpler at-most problems.
