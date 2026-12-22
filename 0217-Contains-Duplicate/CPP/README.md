# Contains Duplicate — C++ Solution

## Approach: Hash Set

Use an `unordered_set` to store values that have already appeared. Before inserting each number, check whether it is already present. If it is, a duplicate has been found.

The call to `reserve(nums.size())` requests enough capacity in advance and can reduce rehashing overhead.

## Algorithm

1. Create an empty `unordered_set<int>`.
2. Reserve capacity for up to the input size.
3. Traverse every number in the array.
4. If the number is already in the set, return `true`.
5. Otherwise, insert the number.
6. If the loop finishes, return `false`.

## Complexity Analysis

| Complexity | Result | Reason |
|:--|:--|:--|
| Average time | O(n) | Average O(1) lookup and insertion per element |
| Auxiliary space | O(n) | The set can store up to n distinct values |

## Source Code

[Open solution.cpp](./solution.cpp)

## Related Links

- [LeetCode — Contains Duplicate](https://leetcode.com/problems/contains-duplicate/)
- [Problem overview](../README.md)
- [Repository home](../../README.md)
