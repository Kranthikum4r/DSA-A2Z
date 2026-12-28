# [Longest Substring with At Most K Distinct Characters](https://leetcode.com/problems/longest-substring-with-at-most-k-distinct-characters/description/)

## Approach: Sliding Window + Two Pointers + Hash Map

### Intuition
- Use two pointers, `left` and `right`, to maintain a sliding window.
- Use an `unordered_map` to store the frequency of each character in the current window.
- Expand the window by moving `right` and update the character frequency.
- The window can contain at most `k` distinct characters.
- If the number of distinct characters exceeds `k`, shrink the window from the left until the condition is satisfied.
- Update the maximum window length at each step.

### Code
```cpp
class Solution {
public:
    int lengthOfLongestSubstringKDistinct(string s, int k) {
        int n = s.size();
        int ans = 0;

        unordered_map<char, int> freq;

        int left = 0;
        for(int right = 0; right < n; right++) {
            freq[s[right]]++;

            while(freq.size() > k) {
                freq[s[left]]--;

                if(freq[s[left]] == 0)
                    freq.erase(s[left]);

                left++;
            }

            ans = max(ans, right - left + 1);
        }

        return ans;
    }
};
```

### Complexity Analysis
- **Time Complexity:** \(O(n)\) — Each character is visited at most twice.
- **Space Complexity:** \(O(\min(n, \Sigma))\) — The map stores at most `k + 1` distinct characters, where \(\Sigma\) is the character set size.

### Key Concept
**Sliding Window:** Find the longest substring containing at most `k` distinct characters using a frequency map and two pointers.
