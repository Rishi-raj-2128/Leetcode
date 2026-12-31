# 26. Remove Duplicates from Sorted Array

- **LeetCode:** [Remove Duplicates from Sorted Array](https://leetcode.com/problems/remove-duplicates-from-sorted-array/)
- **Difficulty:** Easy
- **Topics:** Array, Two Pointers
- **Language:** Java
- **Time Complexity:** O(n)
- **Auxiliary Space Complexity:** O(1)

## Problem

Given an integer array `nums` sorted in non-decreasing order, remove the duplicates in-place so that each unique element appears only once. Return the number of unique elements, `k`.

The first `k` elements of `nums` must contain the unique values in their original order. The values beyond index `k - 1` do not matter.

## Approach: Two Pointers

Because the array is sorted, duplicate values are adjacent.

1. Initialize `k = 1`, since the first element is unique.
2. Scan the array from index `1`.
3. When `nums[i]` differs from the previous element, copy it to `nums[k]` and increment `k`.
4. Return `k`.

## Implementations

- [Java solution](./Java/Solution.java)
- [Java approach and complexity](./Java/README.md)
