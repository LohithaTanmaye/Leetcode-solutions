## Problem: Binary Search (Easy)

**Link:** https://leetcode.com/problems/binary-search/

### Approach

I repeatedly divided the search space in half by comparing the target value with the middle element. Based on the comparison, I discarded one half of the array until the target was found or the range became empty.

### Complexity

- Time: O(log n)
- Space: O(1)

### Notes

Binary Search is one of the most fundamental algorithms and is significantly faster than linear search on sorted data.