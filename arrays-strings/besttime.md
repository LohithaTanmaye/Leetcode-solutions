## Problem: Best Time to Buy and Sell Stock (Easy)

**Link:** https://leetcode.com/problems/best-time-to-buy-and-sell-stock/

### Approach

I maintained the minimum stock price seen so far and calculated the maximum profit obtainable at each step. This allowed me to determine the optimal buy and sell days in a single traversal.

### Complexity

- Time: O(n)
- Space: O(1)

### Notes

Tracking the minimum value while iterating is a useful optimization technique for array problems.