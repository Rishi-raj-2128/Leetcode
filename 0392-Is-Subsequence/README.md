# 392. Is Subsequence

- **LeetCode:** [Is Subsequence](https://leetcode.com/problems/is-subsequence/)
- **Difficulty:** Easy
- **Topics:** Two Pointers, String
- **Language:** Java
- **Time Complexity:** O(|t|)
- **Space Complexity:** O(1)

## Problem

Given two strings `s` and `t`, return `true` if `s` is a subsequence of `t`, or `false` otherwise.

A subsequence is formed by deleting zero or more characters without changing the relative order of the remaining characters.

## Approach: Two Pointers

Use one pointer to track the next character needed from `s` and another pointer to scan `t`.

1. Start both pointers at index `0`.
2. If the current characters match, advance the pointer in `s`.
3. Advance the pointer in `t` on every iteration.
4. If the pointer in `s` reaches the end, every character was matched in order.

This also correctly handles an empty `s`, which is always a subsequence of `t`.

## Implementations

- [Java solution](./Java/Solution.java)
- [Java explanation](./Java/README.md)
