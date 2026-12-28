# Shortest Job First (SJF)
[Problem Link](https://www.geeksforgeeks.org/problems/shortest-job-first/1)

## Problem
Given an array `bt` representing the burst time of processes, find the average waiting time using the **Shortest Job First (SJF)** scheduling algorithm.

SJF schedules the process with the smallest burst time first.

## Approach
1. Sort the burst times in ascending order.
2. Initialize:
   - `wt = 0` to store the total waiting time.
   - `clk = 0` to track the current elapsed time.
3. Traverse the sorted burst times:
   - Add the current clock time to the total waiting time.
   - Increase the clock time by the current burst time.
4. Return the average waiting time.

## Code

```cpp
class Solution {
public:
    int solve(vector<int>& bt) {
        sort(bt.begin(), bt.end());

        int wt = 0;
        int clk = 0;

        for(int x : bt) {
            wt += clk;
            clk += x;
        }

        return wt / bt.size();
    }
};
```

## Example

**Input:**
```
bt = [4, 3, 7, 1]
```

**Sorted Burst Times:**
```
[1, 3, 4, 7]
```

| Process | Burst Time | Waiting Time |
|---------|------------|-------------|
| P1      | 1          | 0           |
| P2      | 3          | 1           |
| P3      | 4          | 4           |
| P4      | 7          | 8           |

Total Waiting Time = 0 + 1 + 4 + 8 = 13

Average Waiting Time = 13 / 4 = 3

**Output:**
```
3
```

## Complexity Analysis

- **Time Complexity:** O(n log n) — Sorting the burst times.
- **Space Complexity:** O(1) — Ignoring the internal sorting space.

## Key Point
SJF minimizes the average waiting time by executing shorter processes before longer processes.
