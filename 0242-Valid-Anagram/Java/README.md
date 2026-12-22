# Java Solution — Valid Anagram

**Approach:** Use a fixed-size frequency array of 26 integers for lowercase English letters. Increment the count for each character in the first string and decrement it for the corresponding character in the second string. If all counts are zero, the strings are anagrams.

## Complexity

- **Time:** O(n), where n is the length of the strings.
- **Auxiliary space:** O(1), because the array always contains 26 integers.

## Code

See [Solution.java](./Solution.java).
