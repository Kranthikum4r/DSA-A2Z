# [Valid Parentheses](https://leetcode.com/problems/valid-parentheses/)

## Approach: Using Stack

### Intuition

- Use a stack to check whether the parentheses are balanced.
- Push every opening bracket `(`, `{`, `[` onto the stack.
- Whenever a closing bracket is encountered, check whether it matches the top element of the stack.
- If the stack is empty or the brackets do not match, return `false`.
- If they match, pop the opening bracket.
- Finally, the string is valid only if the stack is empty.

### Algorithm

1. Initialize an empty stack.
2. Traverse the string character by character.
3. If the character is an opening bracket, push it onto the stack.
4. Otherwise:
   - If the stack is empty, return `false`.
   - Check whether the top opening bracket matches the current closing bracket.
   - If they match, pop the top element.
   - Otherwise, return `false`.
5. After traversal, return `true` if the stack is empty; otherwise, return `false`.

### Code
```cpp
class Solution {
public:
    bool isValid(string s) {
        stack<int> st;

        for(char c : s) {
            if(c == '(' || c == '{' || c == '[') {
                st.push(c);
            }
            else {
                if(st.empty()) return false;
                else if(
                    (st.top() == '(' && c == ')') ||
                    (st.top() == '{' && c == '}') ||
                    (st.top() == '[' && c == ']')
                )
                    st.pop();
                else return false;
            }
        }

        return st.empty();
    }
};
```

### Complexity Analysis

- **Time Complexity:** O(n) — Traverse the string once, and each character is pushed and popped at most once.
- **Space Complexity:** O(n) — In the worst case, all characters are opening brackets and are stored in the stack.

### Key Concepts

- **Stack (LIFO):** Last In, First Out.
- **Opening Brackets:** Push onto the stack.
- **Closing Brackets:** Match with the top element and pop if valid.
- **Matching Order:** The most recently opened bracket must be closed first.
- **Balanced Parentheses:** Every opening bracket must have a corresponding closing bracket in the correct order.
- **Final Check:** The stack must be empty after processing the entire string.
