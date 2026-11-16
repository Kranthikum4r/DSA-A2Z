# Lemonade Change
[Problem Link](https://leetcode.com/problems/lemonade-change/)

## Problem Statement

You are selling lemonade for $5 per cup. Customers are standing in a queue and each customer buys exactly one cup.

Each customer pays using a $5, $10, or $20 bill.

Initially, you have no change. You need to provide the correct change to every customer.

Return `true` if you can provide change to every customer; otherwise, return `false`.

## Approach: Greedy Algorithm

1. Maintain two variables:
   - `five` → Number of $5 bills available.
   - `ten` → Number of $10 bills available.

2. Traverse the bills array:
   - If the customer pays $5, increment `five`.
   - If the customer pays $10:
     - You need one $5 bill as change.
     - If unavailable, return `false`.
     - Otherwise, decrement `five` and increment `ten`.
   - If the customer pays $20:
     - Prefer giving one $10 and one $5 as change.
     - Otherwise, give three $5 bills.
     - If neither is possible, return `false`.

3. If all customers receive the correct change, return `true`.

## C++ Code

```cpp
class Solution {
public:
    bool lemonadeChange(vector<int>& bills) {
        int five = 0, ten = 0;

        for(int b : bills) {
            if(b == 5) {
                five++;
            }
            else if(b == 10) {
                if(five == 0) return false;

                ten++;
                five--;
            }
            else {
                if(ten > 0 && five > 0) {
                    ten--;
                    five--;
                }
                else if(five >= 3) {
                    five -= 3;
                }
                else {
                    return false;
                }
            }
        }

        return true;
    }
};
```

## Complexity Analysis

- **Time Complexity:** `O(N)` – Traverse the bills array once.
- **Space Complexity:** `O(1)` – Only two variables are used.

## Key Observations

- Use a Greedy approach to provide change.
- For a $20 bill, prefer giving one $10 and one $5 instead of three $5 bills.
- Preserve smaller denominations whenever possible because they provide more flexibility for future transactions.

**Pattern:** Greedy Algorithm.
