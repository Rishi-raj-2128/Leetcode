# C++ Solution — Contains Duplicate

**Approach:** Use an `unordered_set` to keep track of values already visited. For each number, check whether it is already in the set. If it is, a duplicate exists; otherwise, insert it.

Reserving space for the input size helps reduce rehashing overhead.

## Complexity

- **Average time:** O(n), where n is the number of elements.
- **Space:** O(n), for storing up to n distinct elements.

## Code

See [solution.cpp](./solution.cpp).
