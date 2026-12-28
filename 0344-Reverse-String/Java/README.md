# Java Solution

## Approach: Two Pointers

The solution swaps the first and last characters, then moves both pointers toward the center. This reverses the array in place without creating another array.

## Complexity Analysis

| Complexity | Result | Reason |
|:--|:--|:--|
| Time | O(n) | Each character is visited at most once as part of a swap. |
| Auxiliary Space | O(1) | Only a temporary character and two pointers are used. |

## Source Code

See [Solution.java](./Solution.java).

## LeetCode

[344. Reverse String](https://leetcode.com/problems/reverse-string/)
