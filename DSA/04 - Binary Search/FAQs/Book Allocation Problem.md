# [Book Allocation Problem](https://takeuforward.org/practice/dsa/book-allocation-problem)

## Approach: Binary Search on Answer + Greedy

### Intuition

We need to allocate books to `m` students such that:
- Each student gets at least one book.
- Each book is allocated to exactly one student.
- Books are allocated in contiguous order.
- The maximum number of pages assigned to any student is minimized.

Instead of directly finding the allocation, we binary search on the **maximum number of pages** a student can receive.

### Algorithm

1. Initialize the search space:
   - `low` = Maximum number of pages in a single book.
   - `high` = Sum of pages of all books.

2. Calculate `mid` as the maximum allowed pages per student.

3. Use a greedy function `canAssign()` to check whether all books can be allocated to at most `m` students without exceeding `mid` pages per student.

4. In `canAssign()`:
   - Start with one student and `total = 0`.
   - Traverse the books.
   - If adding the current book exceeds `maxpages`, assign the book to a new student.
   - If the number of students exceeds `m`, return `false`.
   - Otherwise, continue allocating books.

5. If allocation is possible:
   - Store `mid` as the answer.
   - Search for a smaller maximum page limit using `high = mid - 1`.

6. If allocation is not possible:
   - Increase the page limit using `low = mid + 1`.

7. Return the minimum feasible maximum page limit.

### C++ Solution

```cpp
class Solution {
public:
    bool canAssign(vector<int>& nums, int m, int maxpages) {
        int total = 0;
        int assigned = 1;

        for(int p : nums) {
            if(total + p > maxpages) {
                assigned++;
                total = p;

                if(assigned > m) return false;
            }
            else {
                total += p;
            }
        }

        return true;
    }

    int findPages(vector<int>& nums, int m) {
        int n = nums.size();

        if(m > n) return -1;

        int low = *max_element(nums.begin(), nums.end());
        int high = accumulate(nums.begin(), nums.end(), 0);

        int ans = high;

        while(low <= high) {
            int mid = low + (high - low) / 2;

            if(canAssign(nums, m, mid)) {
                ans = mid;
                high = mid - 1;
            }
            else {
                low = mid + 1;
            }
        }

        return ans;
    }
};
```

### Complexity Analysis

Let:
- `n` = Number of books.
- `sum` = Sum of pages of all books.
- `max` = Maximum pages in a single book.

**Time Complexity:** `O(n * log(sum - max + 1))`

- Binary Search takes `O(log(sum - max + 1))`.
- Each feasibility check takes `O(n)`.

**Space Complexity:** `O(1)`

Only constant extra space is used.

### Key Observations

- The minimum possible answer is the maximum pages in a single book because every book must be allocated to one student.
- The maximum possible answer is the sum of all pages because one student could receive all books.
- Greedy allocation minimizes the number of students required for a given page limit.
- If the greedy allocation requires at most `m` students, we can further divide the allocated books to obtain exactly `m` students, provided `m <= n`.
- If more than `m` students are required, the current page limit is insufficient.

**Pattern:** Binary Search on Answer + Greedy Feasibility Check.
