# Power Set Using Bit Manipulation
[Problem Link](https://takeuforward.org/practice/dsa/power-set-bit-manipulation)

## Problem Statement

Given an array of integers `nums` containing unique elements, return all possible subsets (the power set).

The answer must not contain duplicate subsets.

## Approach: Bit Manipulation (Bitmasking)

### Intuition

Every element has two choices:

- Include the element in the subset.
- Exclude the element from the subset.

For an array containing N elements, the total number of possible subsets is:

\[
2^N
\]

We can represent every subset using a binary number (bitmask).

Each bit represents whether the corresponding element is selected:

- `0` → Exclude the element.
- `1` → Include the element.

### Understanding Bitmasking

Consider:

```text
nums = [1, 2, 3]
```

There are:

\[
2^3 = 8
\]

possible subsets.

| Mask | Binary | Subset |
|---:|---|---|
| 0 | 000 | [] |
| 1 | 001 | [1] |
| 2 | 010 | [2] |
| 3 | 011 | [1, 2] |
| 4 | 100 | [3] |
| 5 | 101 | [1, 3] |
| 6 | 110 | [2, 3] |
| 7 | 111 | [1, 2, 3] |

Every binary number represents one unique subset.

## Algorithm

1. Calculate the total number of subsets using `1 << n`.
2. Iterate through all possible masks from `0` to `(1 << n) - 1`.
3. For every mask:
   - Create an empty temporary vector `temp`.
   - Traverse all array indices.
   - Check whether the corresponding bit is set using `mask & (1 << i)`.
   - If the bit is set, include `nums[i]` in the subset.
4. Add the generated subset to the answer.
5. Return the answer.

## C++ Solution

```cpp
class Solution {
public:
    vector<vector<int>> subsets(vector<int>& nums) {
        int n = nums.size();

        vector<vector<int>> ans;

        // Generate all possible bitmasks
        for(int mask = 0; mask < (1 << n); mask++) {

            vector<int> temp;

            // Check every bit
            for(int i = 0; i < n; i++) {

                // Check if ith bit is set
                if(mask & (1 << i)) {
                    temp.push_back(nums[i]);
                }
            }

            ans.push_back(temp);
        }

        return ans;
    }
};
```

## Understanding the Important Bitwise Operation

```cpp
if(mask & (1 << i))
```

This checks whether the ith bit of the current mask is set.

- `1 << i` creates a number with only the ith bit set.
- `&` checks whether that bit is present in the mask.
- If the result is non-zero, include the corresponding element.

### Example

```text
mask = 5

Binary representation = 101
```

Checking each position:

| i | 1 << i | mask & (1 << i) | Decision |
|---|---|---|---|
| 0 | 001 | 001 | Include nums[0] |
| 1 | 010 | 000 | Exclude nums[1] |
| 2 | 100 | 100 | Include nums[2] |

Result:

```text
[1, 3]
```

## Dry Run

**Input:**

```text
nums = [1, 2, 3]
```

Number of elements:

```text
n = 3
```

Total subsets:

\[
2^3 = 8
\]

Generated subsets:

| Mask | Binary | Selected Elements |
|---:|---|---|
| 0 | 000 | [] |
| 1 | 001 | [1] |
| 2 | 010 | [2] |
| 3 | 011 | [1, 2] |
| 4 | 100 | [3] |
| 5 | 101 | [1, 3] |
| 6 | 110 | [2, 3] |
| 7 | 111 | [1, 2, 3] |

**Output:**

```text
[[], [1], [2], [1, 2], [3], [1, 3], [2, 3], [1, 2, 3]]
```

## Edge Case

**Input:**

```text
nums = [0]
```

Here, N = 1.

Total subsets:

\[
2^1 = 2
\]

| Mask | Binary | Subset |
|---|---|---|
| 0 | 0 | [] |
| 1 | 1 | [0] |

**Output:**

```text
[[], [0]]
```

Note: `[0]` and `[]` are different. The first contains an element with value zero, while the second is empty.

## Complexity Analysis

Let N be the number of elements.

- **Time Complexity:** O(N × 2^N) — We generate 2^N subsets and check N bits for each subset.
- **Space Complexity:** O(N × 2^N) — To store all generated subsets. Auxiliary space per subset is O(N).

## Key Takeaways

1. Every element has two choices: include or exclude.
2. An array of N elements has exactly 2^N subsets.
3. Binary numbers can represent all possible subsets.
4. `1 << n` calculates the total number of possible masks.
5. `mask & (1 << i)` checks whether the ith element is selected.

### Important Bit Manipulation Formulas

| Expression | Meaning |
|---|---|
| `1 << n` | Calculate 2^n |
| `mask & (1 << i)` | Check whether ith bit is set |
| `mask \| (1 << i)` | Set the ith bit |
| `mask ^ (1 << i)` | Toggle the ith bit |

**Core Concept:** Bitmasking converts the include/exclude decisions of subset generation into binary representations, allowing us to generate every possible subset efficiently.
