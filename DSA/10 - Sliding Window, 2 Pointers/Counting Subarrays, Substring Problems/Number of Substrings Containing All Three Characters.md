# [Number of Substrings Containing All Three Characters](https://leetcode.com/problems/number-of-substrings-containing-all-three-characters/)

## Approach: Sliding Window (Two Pointers)

### Intuition
- Use two pointers, `left` and `right`, to maintain a sliding window.
- Maintain a frequency array to count occurrences of `'a'`, `'b'`, and `'c'`.
- Expand the window by moving `right` and updating the frequency.
- Once the window contains all three characters:
  - Every substring starting at `left` and ending anywhere from `right` to `n-1` is valid.
  - Add `n - right` to the answer.
  - Shrink the window by moving `left` and updating the frequency.
- Continue until `right` reaches the end of the string.

### Code
```cpp
class Solution {
public:
    int numberOfSubstrings(string s) {
        int n = s.size();
        int left = 0, right = 0;
        int total = 0;

        vector<int> freq(3, 0);

        while(right < n) {
            freq[s[right] - 'a']++;

            while(freq[0] > 0 && freq[1] > 0 && freq[2] > 0) {
                total += n - right;

                freq[s[left] - 'a']--;
                left++;
            }
            right++;
        }

        return total;
    }
};
```

### Complexity Analysis
- **Time Complexity:** `O(n)` — Each pointer moves through the string at most once.
- **Space Complexity:** `O(1)` — A fixed-size frequency array of size 3 is used.
