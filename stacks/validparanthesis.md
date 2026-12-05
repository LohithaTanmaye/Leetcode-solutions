## Problem: Valid Parentheses (Easy)

**Link:** https://leetcode.com/problems/valid-parentheses/

### Approach

I used a stack to keep track of opening brackets. Whenever a closing bracket appeared, I checked whether it matched the top element of the stack. The string was valid only if all brackets were matched correctly.

### Complexity

- Time: O(n)
- Space: O(n)

### Notes

Stacks are particularly useful for problems involving matching symbols and nested structures.