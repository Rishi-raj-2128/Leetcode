# 283. Move Zeroes

- **LeetCode:** [Move Zeroes](https://leetcode.com/problems/move-zeroes/)
- **Difficulty:** Easy
- **Topics:** Array, Two Pointers
- **Goal:** Move every zero to the end while preserving the relative order of non-zero elements.
- **Constraint:** Modify the array in-place.

## Implementations

- [C++](./CPP/)
- [Java](./Java/)

## Approach

Use an `insertPos` pointer to track the next position where a non-zero element belongs. Traverse the array once. Whenever a non-zero value is found, swap it with the value at `insertPos`, then advance `insertPos`.

This keeps all non-zero elements in their original relative order and moves zeroes to the end.

## Complexity

- **Time:** O(n) — one traversal.
- **Auxiliary space:** O(1) — in-place swaps.
