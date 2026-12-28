# [Fruit Into Baskets](https://leetcode.com/problems/fruit-into-baskets/)

## Approach: Sliding Window + Two Pointers + Hash Map

### Intuition
- Use two pointers, `left` and `right`, to maintain a sliding window.
- Use an `unordered_map` to store the frequency of each fruit type in the current window.
- Expand the window by moving `right` and update the fruit frequency.
- We can collect at most **2 different types of fruits**.
- If the number of distinct fruit types exceeds 2, shrink the window from the left until only 2 types remain.
- Update the maximum window length at each step.

### Code
```cpp
class Solution {
public:
    int totalFruit(vector<int>& fruits) {
        int n = fruits.size();
        int ans = 0;

        unordered_map<int, int> freq;

        int left = 0;
        for(int right = 0; right < n; right++) {
            freq[fruits[right]]++;

            while(freq.size() > 2) {
                freq[fruits[left]]--;

                if(freq[fruits[left]] == 0) 
                    freq.erase(fruits[left]);

                left++;
            }

            ans = max(ans, right - left + 1);
        }

        return ans;
    }
};
```

### Complexity Analysis
- **Time Complexity:** \(O(n)\) — Each element is visited at most twice.
- **Space Complexity:** \(O(1)\) — At most 3 distinct fruit types are stored in the map.

### Key Concept
**Sliding Window:** Find the longest subarray containing at most 2 distinct elements using a frequency map and two pointers.
