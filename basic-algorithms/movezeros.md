## Problem: Move Zeroes (Easy)

**Link:** https://leetcode.com/problems/move-zeroes/

### Approach

I used two pointers. One pointer tracked the position where the next non-zero element should be placed, while the other traversed the array. This moved all non-zero elements forward while preserving their order.

### Complexity

- Time: O(n)
- Space: O(1)

### Notes

Maintaining the relative order of non-zero elements is an important requirement in this problem.