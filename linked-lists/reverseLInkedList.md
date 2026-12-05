## Problem: Reverse Linked List (Easy)

**Link:** https://leetcode.com/problems/reverse-linked-list/

### Approach

I used an iterative approach with three pointers: `prev`, `curr`, and `next`. Starting from the head of the linked list, I traversed each node and reversed its link by making it point to the previous node. After processing all nodes, the `prev` pointer became the new head of the reversed linked list.

This approach efficiently reverses the list in a single traversal without using additional data structures.

### Complexity

- Time: O(n)
- Space: O(1)

### Notes

This problem is a classic linked list question that demonstrates pointer manipulation. Careful handling of the next node is necessary to avoid losing access to the remaining part of the list during reversal. The iterative solution is both time-efficient and memory-efficient.