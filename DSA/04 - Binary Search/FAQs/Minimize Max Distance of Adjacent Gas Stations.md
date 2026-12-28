# [Minimize Max Distance of Adjacent Gas Stations](https://www.geeksforgeeks.org/problems/minimize-max-distance-to-gas-station/1)

## Approach: Binary Search on Answer + Greedy

### Intuition

We are given positions of existing gas stations and need to place `k` additional stations such that the maximum distance between any two adjacent stations is minimized.

Instead of trying every possible placement, we use Binary Search on Answer.

For a given maximum allowed distance `mid`, we calculate how many additional stations are required to ensure that every adjacent gap is at most `mid`.

### Algorithm

1. Initialize the search space:
   - `low = 0` (minimum possible distance).
   - `high` = Maximum distance between two consecutive existing stations.

2. Calculate `mid` as the maximum allowed distance between adjacent stations.

3. Use `required()` to calculate the number of additional stations needed:
   - Traverse every pair of consecutive existing stations.
   - Calculate the gap between them.
   - The number of additional stations required for a gap is:

   `ceil(gap / mid) - 1`

   - Add the required stations for every gap.

4. Check whether the required number of stations exceeds `k`:
   - If `required > k`, the distance is too small. Increase `low = mid`.
   - Otherwise, the distance is feasible. Try a smaller distance using `high = mid`.

5. Continue Binary Search until the difference between `high` and `low` is within the required precision (`1e-6`).

6. Return the minimum feasible distance.

### C++ Solution

```cpp
class Solution {
public:
    int required(vector<int>& stations, int k, double d) {
        int req = 0;
        int n = stations.size();

        for(int i = 0; i < n - 1; i++) {
            req += ceil((stations[i + 1] - stations[i]) / d) - 1;
        }

        return req;
    }

    double minMaxDist(vector<int>& stations, int k) {
        double low = 0;
        double high = 0;

        int n = stations.size();

        for(int i = 1; i < n; i++) {
            high = max(high, (double)(stations[i] - stations[i - 1]));
        }

        while(high - low > 1e-6) {
            double mid = low + (high - low) / 2.0;

            if(required(stations, k, mid) > k) {
                low = mid;
            }
            else {
                high = mid;
            }
        }

        return low;
    }
};
```

### Complexity Analysis

Let:
- `n` = Number of existing gas stations.
- `high` = Maximum initial gap.
- `epsilon` = Required precision (`1e-6`).

**Time Complexity:** `O(n * log(high / epsilon))`

- Finding the maximum gap takes `O(n)`.
- Each feasibility check takes `O(n)`.
- Binary Search takes approximately `O(log(high / epsilon))` iterations.

**Space Complexity:** `O(1)` — Only constant extra space is used.

### Key Observations

- The minimum possible answer approaches `0`.
- The maximum possible answer is the largest gap between consecutive existing stations.
- For a gap of length `gap`, the number of additional stations required is `ceil(gap / mid) - 1`.
- If more than `k` stations are required, the allowed distance is too small.
- If at most `k` stations are required, the distance is feasible.
- Since we are working with floating-point values, we use a precision-based stopping condition instead of `low == high`.

**Pattern:** Binary Search on Answer + Greedy Feasibility Check (Floating-Point Binary Search).
