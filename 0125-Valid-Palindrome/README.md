# 125. Valid Palindrome

[![LeetCode](https://img.shields.io/badge/LeetCode-125-orange?style=flat-square&logo=leetcode)](https://leetcode.com/problems/valid-palindrome/)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen?style=flat-square)
![Topic](https://img.shields.io/badge/Topic-Two%20Pointers-blue?style=flat-square)

## Problem Summary

Determine whether a string is a palindrome after converting uppercase letters to lowercase and removing all non-alphanumeric characters.

## Implementations

| Language | Solution |
|:--|:--|
| C++ | [View C++ solution](./CPP/) |
| Java | [View Java solution](./Java/) |

## Complexity

| Metric | Complexity |
|:--|:--|
| Time | O(n) |
| Auxiliary Space | O(1) |

## Key Technique

Two pointers move inward from both ends. Non-alphanumeric characters are skipped, and remaining characters are compared without regard to case.
