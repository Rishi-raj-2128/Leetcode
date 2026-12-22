# Two Sum — C++ Solution

## Approach: One-Pass Hash Map

Use an `unordered_map` to store each previously visited number and its index. For every current number, search for the value needed to reach the target.

## Algorithm

1. Create an empty hash map to store number-index pairs.
2. Iterate through the array from left to right.
3. Calculate the complement: `target - nums[i]`.
4. If the complement exists in the map, return its stored index and the current index.
5. Otherwise, store the current number and its index.
6. Return an empty vector if no pair is found.

## Complexity Analysis

| Complexity | Result | Reason |
|:--|:--|:--|
| Average time | O(n) | One traversal with average O(1) hash-map operations |
| Auxiliary space | O(n) | The map can store up to n elements |

## Source Code

[Open solution.cpp](./solution.cpp)

## Related Links

- [LeetCode — Two Sum](https://leetcode.com/problems/two-sum/)
- [Problem overview](../README.md)
- [Repository home](../../README.md)
