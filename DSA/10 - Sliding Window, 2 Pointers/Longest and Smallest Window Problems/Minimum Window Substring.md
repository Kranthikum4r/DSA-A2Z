# [76. Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/)

## Approach: Sliding Window + Two Pointers + Hash Map

### Intuition
- Use two pointers, `left` and `right`, to maintain a sliding window.
- Use two frequency maps:
  - `freqt` stores the frequency of each character in the target string `t`.
  - `freqs` stores the frequency of each character in the current window of `s`.
- `required` stores the number of distinct characters in `t`.
- `formed` tracks how many distinct characters in the current window have reached their required frequencies.

### Algorithm
1. Calculate the frequency of each character in `t`.
2. Expand the window by moving `right` and update the frequency of the current character.
3. If a character's frequency in the window becomes equal to its required frequency, increment `formed`.
4. When `formed == required`, the current window contains all required characters.
5. Update the minimum window length and starting position.
6. Shrink the window from the left to find a smaller valid window.
7. If removing a character makes its frequency insufficient, decrement `formed`.
8. Return the minimum window substring. If no valid window exists, return an empty string.

### Code
```cpp
class Solution {
public:
    string minWindow(string s, string t) {
        if(s.length() < t.length()) {
            return "";
        }

        unordered_map<char, int> freqt;
        for(char c : t) {
            freqt[c]++;
        }

        int required = freqt.size();
        int formed = 0;

        int n = s.length();
        unordered_map<char, int> freqs;

        int left = 0;
        int start = 0;
        int ans = INT_MAX;

        for(int right = 0; right < n; right++) {
            char c = s[right];
            freqs[c]++;

            if(freqt.count(c) && freqs[c] == freqt[c]) {
                formed++;
            }

            while(formed == required) {
                if(ans > right - left + 1) {
                    ans = right - left + 1;
                    start = left;
                }

                char ch = s[left];
                freqs[ch]--;

                if(freqt.count(ch) && freqs[ch] < freqt[ch]) {
                    formed--;
                }

                left++;
            }
        }

        return ans == INT_MAX ? "" : s.substr(start, ans);
    }
};
```

### Complexity Analysis
- **Time Complexity:** \(O(n+m)\) average, where `n` is the length of `s` and `m` is the length of `t`. Each pointer moves at most `n` times, and hash map operations take \(O(1)\) average time.
- **Space Complexity:** \(O(|\Sigma|)\), where \(\Sigma\) represents the character set stored in the frequency maps.

### Key Concepts
- **Sliding Window:** Expand and shrink the window to find the smallest valid substring.
- **Frequency Map:** Track the occurrence of each character.
- **Formed vs Required:** Avoid repeatedly checking the entire frequency map.
- **Variable-Size Window:** Expand until the condition is satisfied, then shrink to minimize the window.
