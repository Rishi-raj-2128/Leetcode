# 27. Remove Element

- **LeetCode:** [Remove Element](https://leetcode.com/problems/remove-element/)
- **Difficulty:** Easy
- **Topics:** Array, Two Pointers
- **Language:** Java
- **Time Complexity:** O(n)
- **Auxiliary Space Complexity:** O(1)

## Problem

Given an integer array `nums` and an integer `val`, remove all occurrences of `val` in-place. The order of the remaining elements may change. Return the number of elements that are not equal to `val`.

The first `k` elements of `nums` must contain the elements that are not equal to `val`.

## Approach: Two Pointers

Use a read pointer `i` to scan the array and a write pointer `k` to mark the next position for a retained value.

1. Initialize `k` to zero.
2. Scan every element with `i`.
3. When `nums[i]` is not equal to `val`, copy it to `nums[k]` and increment `k`.
4. Return `k` as the count of retained elements.

## Implementations

- [Java solution](./Java/Solution.java)
- [Java explanation](./Java/README.md)
