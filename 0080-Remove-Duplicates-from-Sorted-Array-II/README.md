# 80. Remove Duplicates from Sorted Array II

- **LeetCode:** [Remove Duplicates from Sorted Array II](https://leetcode.com/problems/remove-duplicates-from-sorted-array-ii/)
- **Difficulty:** Medium
- **Topics:** Array, Two Pointers

## Problem Summary

Given a sorted integer array, remove duplicates in-place so that each distinct value appears at most twice. Return the number of elements `k) in the resulting prefix. The first `k` elements must contain the valid result.

## Approach

Use a write pointer `k). Since the input is sorted, a value should be written if fewer than two values have been kept so far, or if it differs from the value two positions behind the write pointer.

## Complexity

- **Time:** O(n), one pass through the array.
- **Auxiliary space:** O(1), in-place modification.

## Implementations

- [Java solution](./Java/)
