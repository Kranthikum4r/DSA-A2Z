# Divide Two Integers
[Problem Link](https://leetcode.com/problems/divide-two-integers/)

## Problem Statement

Given two integers `dividend` and `divisor`, divide them without using multiplication (`*`), division (`/`), or modulo (`%`) operators.

Return the quotient after dividing `dividend` by `divisor`, truncating toward zero.

If the quotient exceeds the 32-bit signed integer range, clamp it to `INT_MAX` or `INT_MIN`.

## Approach: Bit Manipulation (Binary Exponential Subtraction)

### Intuition

Instead of repeatedly subtracting the divisor from the dividend, we use bit shifting to subtract larger multiples of the divisor.

Since shifting a number left by `shift` positions is equivalent to multiplying it by \(2^{shift}\), we can efficiently find the largest multiple of the divisor that fits into the remaining dividend.

For example:

```text
20 / 3

3 × 4 = 12
3 × 2 = 6
3 × 1 = 3

12 + 6 + 3 = 21  (too much)
```

Instead, we select the largest valid chunks:

```text
20 - 12 = 8
 8 -  6 = 2

Quotient = 4 + 2 = 6
```

Therefore, `20 / 3 = 6`.

### Algorithm

**Step 1: Determine the sign**

```cpp
bool negative = (dividend < 0) ^ (divisor < 0);
```

- XOR determines whether exactly one operand is negative.
- If the signs differ, the result is negative.

**Step 2: Convert both numbers to positive values**

```cpp
long long divid = llabs((long long)dividend);
long long divis = llabs((long long)divisor);
```

We use `long long` because the absolute value of `INT_MIN` cannot be represented by a 32-bit `int`.

**Step 3: Calculate the quotient using bit shifting**

```cpp
for(int shift = 31; shift >= 0; shift--) {
    long long chunk = divis << shift;

    if(divid >= chunk) {
        divid -= chunk;
        quotient += (1LL << shift);
    }
}
```

- Start from the highest bit position (31).
- Calculate the divisor multiplied by \(2^{shift}\).
- If the chunk fits into the remaining dividend:
  - Subtract it from the dividend.
  - Add \(2^{shift}\) to the quotient.
- Continue until all bit positions are checked.

**Step 4: Restore the sign**

```cpp
long long result = negative ? -quotient : quotient;
```

**Step 5: Handle integer overflow**

```cpp
if(result > INT_MAX) return INT_MAX;
if(result < INT_MIN) return INT_MIN;
```

Clamp the result to the valid 32-bit signed integer range.

## C++ Solution

```cpp
class Solution {
public:
    int divide(int dividend, int divisor) {
        bool negative = (dividend < 0) ^ (divisor < 0);

        long long quotient = 0;

        long long divid = llabs((long long)dividend);
        long long divis = llabs((long long)divisor);

        for(int shift = 31; shift >= 0; shift--) {
            long long chunk = divis << shift;

            if(divid >= chunk) {
                divid -= chunk;

                quotient += (1LL << shift);
            }
        }

        long long result = negative ? -quotient : quotient;

        if(result > INT_MAX) return INT_MAX;
        if(result < INT_MIN) return INT_MIN;

        return (int)result;
    }
};
```

## Dry Run

**Input:**

```text
dividend = 20
divisor = 3
```

Initial values:

```text
divid = 20
divis = 3
quotient = 0
```

We check different shifts:

| Shift | Chunk = 3 × 2^shift | Remaining dividend | Quotient |
|---|---:|---:|---:|
| 3 | 24 | 20 | 0 |
| 2 | 12 | 8 | 4 |
| 1 | 6 | 2 | 6 |
| 0 | 3 | 2 | 6 |

The chunks 12 and 6 are subtracted successfully.

Final result:

```text
quotient = 6
remaining dividend = 2
```

**Output:**

```text
6
```

## Edge Cases

| Dividend | Divisor | Expected Output |
|---:|---:|---:|
| -2147483648 | -1 | 2147483647 |
| -2147483648 | 1 | -2147483648 |
| 10 | 3 | 3 |
| 7 | -3 | -2 |
| 0 | 5 | 0 |

## Complexity Analysis

- **Time Complexity:** O(32) = O(1) — We iterate through 32 bit positions.
- **Space Complexity:** O(1) — Only a constant amount of extra space is used.

## Important Bit Manipulation Concepts

| Operation | Meaning |
|---|---|
| `x << i` | Multiply x by 2^i |
| `1LL << i` | Calculate 2^i using long long |
| `a ^ b` | Determine whether signs differ |
| `llabs(x)` | Calculate absolute value safely for long long |

## Key Takeaways

1. Left shifting helps calculate powers-of-two multiples efficiently.
2. Greedy subtraction allows us to construct the quotient from the largest possible chunks.
3. Use `long long` to avoid overflow when handling `INT_MIN`.
4. XOR is useful for determining the sign of the result.
5. Always handle the special case `INT_MIN / -1`, whose mathematical result exceeds `INT_MAX`.

**Core Concept:** Instead of subtracting the divisor one at a time, subtract its largest possible powers-of-two multiples to calculate the quotient efficiently.
