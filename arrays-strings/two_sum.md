## Problem: Two Sum (Easy)

**Link:** https://leetcode.com/problems/two-sum/

### Approach

I used a hash map to store numbers and their indices as I traversed the array. For each element, I checked whether the complement required to reach the target already existed in the map. This allowed the answer to be found in a single pass.

### Complexity

- Time: O(n)
- Space: O(n)

### Notes

This problem demonstrates how hash tables can significantly improve lookup efficiency compared to nested loops.