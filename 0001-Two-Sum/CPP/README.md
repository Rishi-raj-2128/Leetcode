# C++ Solution

## Approach: Hash Map

Use an `unordered_map` to store each previously visited number and its index.

1. Iterate through the array.
2. Calculate the complement: `target - nums[i]`.
3. If the complement is already in the map, return its stored index and the current index.
4. Otherwise, store the current number and its index.

## Complexity Analysis

- **Time Complexity:** (O(n)) average — each element is processed once, with average constant-time hash-map operations.
- **Space Complexity:** (O(n)) — the hash map can store up to (n) elements.

## Code

See [solution.cpp](./solution.cpp).