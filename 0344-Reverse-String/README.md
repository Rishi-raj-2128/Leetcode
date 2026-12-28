# 344. Reverse String

- **LeetCode:** [Reverse String](https://leetcode.com/problems/reverse-string/)
- **Difficulty:** Easy
- **Topics:** String, Two Pointers
- **Language:** Java

## Problem Summary

Reverse the input character array in place. The operation must use constant extra space.

## Approach

Use two pointers:
1. Set `left` to the first index and `right` to the last index.
2. Swap the characters at those positions.
3. Move `left` forward and `right` backward.
4. Continue until the pointers meet or cross.

## Complexity

- **Time:** O(n), where n is the length of the array.
- **Auxiliary Space:** O(1).

## Implementations

- [Java Solution](./Java/)
