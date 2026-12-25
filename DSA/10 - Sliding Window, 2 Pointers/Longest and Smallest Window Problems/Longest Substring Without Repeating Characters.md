# [Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/)

## Approach: Sliding Window + Two Pointers

### Intuition
- Use two pointers, `left` and `right`, to maintain a sliding window.
- Use a `present` array to track characters currently present in the window.
- Expand the window by moving `right`.
- If the current character is already present, shrink the window from the left until the duplicate is removed.
- Mark the current character as present and update the maximum window length.

### Code
```cpp
class Solution {
public:
    int lengthOfLongestSubstring(string s) {
        vector<int> present(26, 0);

        int left = 0;
        int maxLen = 0;

        for(int right = 0; right < s.size(); right++) {
            int currentIndex = s[right] - 'a';

            while(present[currentIndex]) {
                int leftIndex = s[left] - 'a';

                present[leftIndex] = 0;
                left++;
            }

            present[currentIndex] = 1;

            maxLen = max(maxLen, right - left + 1);
        }

        return maxLen;
    }
};
```

### Complexity Analysis
- **Time Complexity:** \(O(n)\) — Each character is visited at most twice.
- **Space Complexity:** \(O(1)\) — The `present` array has a fixed size of 26.

### Key Concept
**Sliding Window:** Maintain a window containing only unique characters by expanding the right pointer and shrinking the left pointer whenever a duplicate is encountered.
