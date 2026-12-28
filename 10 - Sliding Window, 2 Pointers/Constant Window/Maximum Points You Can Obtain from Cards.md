# [Sliding Window](https://takeuforward.org/blogs/data-structure-and-algorithm/sliding-window-and-two-pointers/template-mental-model?source=strivers-a2z-dsa-sheet)
# [Maximum Points You Can Obtain from Cards](https://leetcode.com/problems/maximum-points-you-can-obtain-from-cards/)

## Approach: Sliding Window (Prefix + Suffix)

### Intuition
- We need to select exactly `k` cards from either the beginning or the end of the array.
- Initially, take all `k` cards from the beginning and calculate their sum.
- Then, gradually replace cards from the beginning with cards from the end.
- At each step, calculate the updated score and maintain the maximum score.

### Algorithm
1. Calculate the sum of the first `k` elements.
2. Store this sum as the initial maximum score.
3. Iterate `k` times:
   - Add one card from the end of the array.
   - Remove one card from the beginning of the previously selected cards.
   - Update the maximum score.
4. Return the maximum score.

### Code
```cpp
class Solution {
public:
    int maxScore(vector<int>& cardPoints, int k) {
        int n = cardPoints.size();

        int score = 0;
        for(int i = 0; i < k; i++) {
            score += cardPoints[i];
        }

        if(n == k) return score;

        int maxscore = score;
        for(int i = 0; i < k; i++) {
            score += cardPoints[n - i - 1];
            score -= cardPoints[k - i - 1];

            maxscore = max(maxscore, score);
        }

        return maxscore;
    }
};
```

### Complexity Analysis
- **Time Complexity:** `O(k)` – We iterate through the first `k` elements and then perform `k` replacements.
- **Space Complexity:** `O(1)` – Only a few extra variables are used.

### Key Concept
Instead of checking all possible combinations, we start with `k` cards from the left and gradually replace them with cards from the right to find the maximum score.
