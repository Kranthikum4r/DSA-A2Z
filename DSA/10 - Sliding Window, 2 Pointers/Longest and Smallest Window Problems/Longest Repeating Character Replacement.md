# [Longest Repeating Character Replacement](https://leetcode.com/problems/longest-repeating-character-replacement/)

## Approach: Sliding Window + Two Pointers + Frequency Array

### Intuition
- Use two pointers, `left` and `right`, to maintain a sliding window.
- Use a frequency array to store the count of each uppercase character in the current window.
- Track `maxfreq`, the maximum frequency of a character in the current window.
- The number of replacements required to make all characters in the window identical is:

  `window length - maxfreq`

- If the required replacements exceed `k`, shrink the window from the left.
- Update the maximum valid window length at each step.

### Code
```cpp
class Solution {
public:
    int characterReplacement(string s, int k) {
        int n = s.length();

        vector<int> freq(26, 0);
        int maxfreq = 0;
        int ans = 0;

        int left = 0;
        for(int right = 0; right < n; right++) {
            int idx = s[right] - 'A';
            freq[idx]++;

            maxfreq = max(maxfreq, freq[idx]);

            while(right - left + 1 - maxfreq > k) {
                freq[s[left] - 'A']--;
                left++;
            }

            ans = max(ans, right - left + 1);
        }

        return ans;
    }
};
```

### Complexity Analysis
- **Time Complexity:** \(O(n)\) — Each character is processed at most twice.
- **Space Complexity:** \(O(1)\) — The frequency array has a fixed size of 26.

### Key Concept
**Sliding Window:** Maintain a window where the number of characters that need to be replaced is at most `k`.

**Important:** `maxfreq` is not updated when shrinking the window. This is intentional. It may become slightly outdated, but it does not affect the correctness of the maximum length returned by this approach.
