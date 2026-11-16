# Jump Game
[Problem Link](https://leetcode.com/problems/jump-game/)

## Problem Statement

Given an array `nums`, where each element represents the maximum number of steps you can jump forward from that position, determine whether you can reach the last index starting from the first index.

Return `true` if you can reach the last index; otherwise, return `false`.

## Approach: Greedy Algorithm

1. Initialize `farthest = 0` to track the maximum index reachable so far.
2. Traverse the array:
   - If `i > farthest`, the current index cannot be reached. Return `false`.
   - Update the farthest reachable position:
     `farthest = max(farthest, i + nums[i])`
   - If `farthest >= n - 1`, the last index is reachable. Return `true`.
3. If the loop completes, return `true`.

## C++ Code

```cpp
class Solution {
public:
    bool canJump(vector<int>& nums) {
        int n = nums.size();
        int farthest = 0;

        for(int i = 0; i < n; i++) {
            if(i > farthest) return false;

            farthest = max(farthest, i + nums[i]);

            if(farthest >= n - 1) return true;
        }

        return true;
    }
};
```

## Complexity Analysis

- **Time Complexity:** `O(N)` – Traverse the array once.
- **Space Complexity:** `O(1)` – Only a variable is used.

## Key Observations

- `farthest` stores the maximum reachable index.
- We don't need to explore every possible jump.
- If the current index exceeds `farthest`, we cannot reach that position.
- Greedily maintain the maximum reachable position at every step.

**Pattern:** Greedy Algorithm.
