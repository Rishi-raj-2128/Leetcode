# Java — Remove Element

## Approach

The implementation uses two pointers:

- `i` scans each element in the input array.
- `k` marks the next position where a value different from `val` should be written.

Whenever `nums[i] != val`, write that value at `nums[k]` and increment `k`. Values equal to `val` are skipped. Return `k` after the scan.

## Complexity

- **Time:** O(n), because the array is scanned once.
- **Auxiliary Space:** O(1), because the algorithm modifies the input array and uses only a constant number of variables.

## Source

See [Solution.java](./Solution.java).
