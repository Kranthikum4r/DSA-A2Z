# 104. Assign Cookies
[Problem Link](https://takeuforward.org/practice/dsa/assign-cookies?tab=problem)

## Problem Statement

Given two arrays:

- `Student[]` – represents the minimum cookie size required by each student.
- `Cookie[]` – represents the available cookie sizes.

Each student can receive at most one cookie. A student is satisfied if the assigned cookie size is greater than or equal to their requirement.

Find the maximum number of students who can be satisfied.

## Approach: Greedy + Two Pointers

1. Sort both arrays in ascending order.
2. Initialize two pointers:
   - `i = 0` → points to the current student.
   - `j = 0` → points to the current cookie.
3. Traverse both arrays:
   - If `Student[i] <= Cookie[j]`, assign the cookie to the student and increment `i`.
   - Always increment `j` to move to the next cookie.
4. Continue until either all students or all cookies have been processed.
5. Return `i`, which represents the number of satisfied students.

## C++ Code

```cpp
class Solution {    
public:
    int findMaximumCookieStudents(vector<int>& Student,
                                  vector<int>& Cookie) {

        sort(Student.begin(), Student.end());
        sort(Cookie.begin(), Cookie.end());

        int i = 0, j = 0;

        while(i < Student.size() && j < Cookie.size()) {

            if(Student[i] <= Cookie[j]) {
                i++;
            }

            j++;
        }

        return i;
    }
};
```

## Dry Run

**Input:**

```cpp
Student = [1, 2, 3]
Cookie  = [1, 1]
```

After sorting:

```cpp
Student = [1, 2, 3]
Cookie  = [1, 1]
```

| Step | Student[i] | Cookie[j] | Condition | Action |
|---|---:|---:|---|---|
| 1 | 1 | 1 | 1 <= 1 | Assign cookie, i++, j++ |
| 2 | 2 | 1 | 2 <= 1 (False) | j++ |

**Output:**

```cpp
1
```

## Complexity Analysis

Let:
- `N` = number of students.
- `M` = number of cookies.

- **Time Complexity:** `O(N log N + M log M)`
  - Sorting students: `O(N log N)`.
  - Sorting cookies: `O(M log M)`.
  - Two-pointer traversal: `O(N + M)`.

- **Space Complexity:** `O(1)` auxiliary space, excluding sorting implementation details.

## Key Observations

- Greedy strategy: Satisfy students with the smallest requirements first.
- Always try to assign the smallest suitable cookie.
- If a cookie is too small, skip it and try the next cookie.
- Each student and cookie can be considered at most once.
- The number of satisfied students is represented by pointer `i`.

**Pattern:** Greedy Algorithm + Sorting + Two Pointers.
