# Minimum Window Subsequence

[GeeksforGeeks – Minimum Window Subsequence](https://www.geeksforgeeks.org/problems/minimum-window-subsequence/1)

## Approach: Sliding Window + Two Pointers (Forward and Backward Traversal)

### Intuition
- Use two pointers, `left` and `right`, to maintain a candidate window in `s1`.
- Use `j` to track the current character to be matched in `s2`.
- Expand the window by moving `right` forward.
- Whenever `s1[right] == s2[j]`, increment `j`.
- Once all characters of `s2` are matched (`j == n`), a valid window is found.
- Store the ending index and move backward from `right` to find the earliest possible starting position of the valid window.
- Update the minimum window length and starting index.
- Start searching for another valid window from the next position after the current window's starting index.

### Algorithm
1. Initialize `left`, `right` and `j = 0`.
2. Expand the window by moving `right` forward.
3. Match characters of `s2` in their relative order.
4. When all characters are matched, backtrack from `right` to find the minimum starting position.
5. Update the answer if the current window is smaller.
6. Reset `j` and continue searching from `left + 1`.
7. Return the minimum window substring. If no valid window exists, return an empty string.

### Code
```cpp
class Solution {
public:
    string minWindow(string& s1, string& s2) {
        int m = s1.length();
        int n = s2.length();

        if(n == 0 || m < n) return "";

        int left = 0, right = 0;
        int start = 0;
        int ans = INT_MAX;

        int j = 0;

        while(right < m) {
            if(s1[right] == s2[j]) j++;

            if(j == n) {
                int end = right;
                int k = right;
                j--;

                // Shrink window from right to left
                while(j >= 0) {
                    if(s1[k] == s2[j]) j--;
                    k--;
                }

                left = k + 1;

                if(end - left + 1 < ans) {
                    ans = end - left + 1;
                    start = left;
                }

                // Try finding another smaller window
                right = left + 1;
                j = 0;
            }
            else {
                right++;
            }
        }

        return ans == INT_MAX ? "" : s1.substr(start, ans);
    }
};
```

### Complexity Analysis
- **Time Complexity:** \(O(m \times n)\) in the worst case, where `m` is the length of `s1` and `n` is the length of `s2`.
- **Space Complexity:** \(O(1)\) — Only a few variables are used.

### Key Concepts
- **Forward Traversal:** Expand the window until all characters of `s2` are matched in order.
- **Backward Traversal:** Shrink the window from the right to find the earliest possible starting position.
- **Variable-Size Window:** Find a valid subsequence and minimize its window length.
- **Reprocessing:** Start the next search from `left + 1` to explore potentially smaller windows.

### Important Observation
Unlike Minimum Window Substring, character frequencies are not required here. The relative order of characters must be preserved, which is why forward matching and backward shrinking are used.
