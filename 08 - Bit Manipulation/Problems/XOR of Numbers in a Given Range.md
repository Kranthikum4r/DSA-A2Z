# XOR of Numbers in a Given Range
[Problem Link](https://www.geeksforgeeks.org/problems/find-xor-of-numbers-from-l-to-r/1)

## Problem Statement

Given two integers `l` and `r`, find the XOR of all integers in the range `[l, r]` (both inclusive).

For example:

**Input:**
```cpp
l = 3, r = 6
```

**Output:**
```cpp
2
```

**Explanation:**

\[
3 \oplus 4 \oplus 5 \oplus 6 = 2
\]

---

## Approach: Prefix XOR + XOR Property

Instead of calculating the XOR of every number from `l` to `r`, we can use a mathematical pattern.

### 1. XOR Properties

Important properties of XOR:

- `a ^ a = 0`
- `a ^ 0 = a`
- `a ^ b = b ^ a` (Commutative)
- `(a ^ b) ^ c = a ^ (b ^ c)` (Associative)

### 2. Prefix XOR Pattern

Define:

\[
prefixXOR(n) = 1 \oplus 2 \oplus 3 \oplus \cdots \oplus n
\]

The result follows a repeating pattern based on `n % 4`.

| `n % 4` | Prefix XOR |
|---|---|
| 0 | `n` |
| 1 | `1` |
| 2 | `n + 1` |
| 3 | `0` |

We can implement this pattern using four conditions.

### 3. XOR of a Range

We know:

\[
prefixXOR(r) = 1 \oplus 2 \oplus \cdots \oplus (l-1) \oplus l \oplus \cdots \oplus r
\]

Therefore:

\[
\boxed{XOR(l,r) = prefixXOR(l-1) \oplus prefixXOR(r)}
\]

The numbers from `1` to `l-1` cancel out because:

\[
x \oplus x = 0
\]

Only the XOR of numbers from `l` to `r` remains.

---

## C++ Solution

```cpp
class Solution {
public:
    int prefixXOR(int n) {
        int rem = n % 4;

        if(rem == 0) {
            return n;
        }
        if(rem == 1) {
            return 1;
        }
        if(rem == 2) {
            return n + 1;
        }

        return 0;
    }

    int findXOR(int l, int r) {
        if(l > r) return 0;

        return prefixXOR(l - 1) ^ prefixXOR(r);
    }
};
```

---

## Dry Run

**Input:**
```cpp
l = 3, r = 6
```

We need:

\[
XOR(3,6) = prefixXOR(2) \oplus prefixXOR(6)
\]

**Step 1: Calculate `prefixXOR(2)`**

```cpp
rem = 2 % 4 = 2
```

Therefore:

```cpp
prefixXOR(2) = 2 + 1 = 3
```

**Step 2: Calculate `prefixXOR(6)`**

```cpp
rem = 6 % 4 = 2
```

Therefore:

```cpp
prefixXOR(6) = 6 + 1 = 7
```

**Step 3: Calculate range XOR**

```cpp
return 3 ^ 7;
```

\[
3 \oplus 7 = 4
\]

So the result is:

```cpp
4
```

---

## Complexity Analysis

Let `N` represent the size of the input range.

| Complexity | Value | Reason |
|---|---|---|
| Time | `O(1)` | Only a few conditions and XOR operations |
| Auxiliary Space | `O(1)` | No additional data structures |

This is more efficient than iterating through every number in the range, which takes `O(r - l + 1)` time.

---

## Key Takeaways

1. XOR of a number with itself is zero.
2. Prefix XOR follows a repeating pattern based on `n % 4`.
3. XOR of a range can be calculated using two prefix XOR values.
4. This approach avoids loops and solves the problem in constant time.

**Important Formula:**

\[
\boxed{XOR(l,r) = prefixXOR(l-1) \oplus prefixXOR(r)}
\]
