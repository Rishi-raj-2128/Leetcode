# C++ Solution — Valid Palindrome

[![Language](https://img.shields.io/badge/Language-C++-00599C?style=flat-square&logo=cplusplus)](https://isocpp.org/)
[![Technique](https://img.shields.io/badge/Technique-Two%20Pointers-blue?style=flat-square)](https://leetcode.com/problems/valid-palindrome/)

## Approach

Use two pointers, one at the beginning and one at the end of the string. Skip non-alphanumeric characters with `isalnum()`. Compare the remaining characters using `tolower()` so uppercase and lowercase letters are treated equally.

## Algorithm

1. Initialize `left = 0` and `right = s.length() - 1`.
2. Advance `left` while it points to a non-alphanumeric character.
3. Decrease `right` while it points to a non-alphanumeric character.
4. Compare the lowercase versions of the characters at both pointers.
5. If they differ, return `false`; otherwise move both pointers inward.
6. Return `true` if every comparison succeeds.

## Complexity Analysis

- **Time Complexity:** O(n), since each pointer traverses the string at most once.
- **Auxiliary Space Complexity:** O(1), since only two pointers are used.

## Source Code

See [solution.cpp](./solution.cpp).

## Related Problem

[LeetCode 125 — Valid Palindrome](https://leetcode.com/problems/valid-palindrome/)
