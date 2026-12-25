# C++ — Move Zeroes

**Problem:** [LeetCode 283 — Move Zeroes](https://leetcode.com/problems/move-zeroes/)

## Approach: Two Pointers

- `i` scans every element.
- `insertPos` stores the next position for a non-zero value.
- When `nums[i]` is non-zero, swap `nums[i]` with `nums[insertPos]` and increment `insertPos`.

## Complexity

- **Time:** O(n)
- **Auxiliary space:** O(1)

See [solution.cpp](./solution.cpp).
