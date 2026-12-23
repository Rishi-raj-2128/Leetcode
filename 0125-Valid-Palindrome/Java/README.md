# Java Solution — Valid Palindrome

[![Language](https://img.shields.io/badge/Language-Java-orange?style=flat-square&logo=openjdk)](https://www.java.com/)
[![Technique](https://img.shields.io/badge/Technique-Two%20Pointers-blue?style=flat-square)](https://leetcode.com/problems/valid-palindrome/)

## Approach

Use two pointers: one starts at the beginning of the string and the other at the end. Skip characters that are not letters or digits. Compare the remaining characters after converting both to lowercase.

## Algorithm

1. Initialize `left = 0` and `right = s.length() - 1`.
2. Move `left` forward while it points to a non-alphanumeric character.
3. Move `right` backward while it points to a non-alphanumeric character.
4. Compare both characters case-insensitively. Return `false` if they differ.
5. Move both pointers inward and repeat.
6. If all comparisons pass, return `true`.

## Complexity Analysis

- **Time Complexity:** O(n), because each character is visited at most a constant number of times.
- **Auxiliary Space Complexity:** O(1), because the algorithm uses only two pointers and no additional data structure.

## Source Code

See [Solution.java](./Solution.java).

## Related Problem

[LeetCode 125 — Valid Palindrome](https://leetcode.com/problems/valid-palindrome/)
