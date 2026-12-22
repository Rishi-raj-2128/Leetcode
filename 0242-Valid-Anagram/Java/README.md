# Valid Anagram — Java Solution

## Approach: Character Frequency Array

Use an integer array of size 26 to count lowercase English letters. Increment the count for each character in the first string and decrement the count for the corresponding character in the second string. If every count is zero, both strings contain exactly the same characters with the same frequencies.

## Algorithm

1. If the two string lengths differ, return `false`.
2. Create an integer array of size 26.
3. For each index, increment the count for the character in `s`.
4. Decrement the count for the character in `t`.
5. Check every count. If any value is non-zero, return `false`.
6. Return `true` when all counts are zero.

## Complexity Analysis

| Complexity | Result | Reason |
|:--|:--|:--|
| Time | O(n) | One pass over both strings and one fixed 26-element check |
| Auxiliary space | O(1) | The frequency array always has 26 integers |

> **Constraint note:** This implementation assumes lowercase English letters, matching the problem's character constraints.

## Source Code

[Open Solution.java](./Solution.java)

## Related Links

- [LeetCode — Valid Anagram](https://leetcode.com/problems/valid-anagram/)
- [Problem overview](../README.md)
- [Repository home](../../README.md)
