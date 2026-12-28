# Fractional Knapsack
[Problem Link](https://www.geeksforgeeks.org/problems/fractional-knapsack-1587115620/1)

## Problem Statement
Given two arrays `val[]` and `wt[]`, representing the values and weights of items, and a knapsack with a maximum capacity, maximize the total value by selecting items.

Unlike the 0/1 Knapsack problem, we can take fractions of an item.

## Approach: Greedy Algorithm

1. Calculate the value-to-weight ratio for every item:
   \[
   ratio = \frac{value}{weight}
   \]

2. Store each item's ratio and weight in a vector of pairs.

3. Sort the items in descending order based on their value-to-weight ratio.

4. Traverse the sorted items:
   - If the current item fits completely, take the entire item.
   - Add its value to the answer and decrease the remaining capacity.
   - Otherwise, take the fraction that fits and add its proportional value.
   - Stop once the knapsack is full.

5. Return the maximum total value.

## C++ Code

```cpp
class Solution {
public:
    double fractionalKnapsack(vector<long long>& val,
                               vector<long long>& wt,
                               long long capacity) {

        vector<pair<double, int>> ratio;

        int n = val.size();

        for(int i = 0; i < n; i++) {
            ratio.push_back({
                (double)val[i] / wt[i],
                wt[i]
            });
        }

        double ans = 0;
        long long weight = capacity;

        sort(ratio.begin(), ratio.end(),
             greater<pair<double, int>>());

        for(int i = 0; i < n; i++) {

            if(weight >= ratio[i].second) {
                ans += ratio[i].first * ratio[i].second;
                weight -= ratio[i].second;
            }
            else {
                ans += weight * ratio[i].first;
                break;
            }
        }

        return ans;
    }
};
```

## Complexity Analysis

Let `N` be the number of items.

- **Time Complexity:** `O(N log N)`
  - Calculating ratios takes `O(N)`.
  - Sorting takes `O(N log N)`.
  - Traversing the items takes `O(N)`.

- **Space Complexity:** `O(N)`
  - An additional vector of pairs stores the ratio and weight of each item.

## Key Observations

- Fractional Knapsack is solved using the **Greedy Algorithm**.
- Always prioritize the item with the highest value-to-weight ratio.
- We can take an entire item or a fraction of it.
- Sorting helps us make locally optimal choices to achieve the globally optimal answer.

**Important:** Fractional Knapsack uses a Greedy approach, whereas 0/1 Knapsack generally requires Dynamic Programming.
