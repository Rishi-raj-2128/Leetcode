# Java — Remove Duplicates from Sorted Array

## Approach

The array is sorted, so equal values appear next to each other. The variable `i` scans the array, while `k` marks the next position for a unique value.

When `nums[i] != nums[i - 1]`, the current value is new. Copy it to `nums[k]` and increment `k`. Return `k` after the scan.

## Complexity

- **Time:** O(n) — one pass through the array.
- **Auxiliary Space:** O(1) — the array is modified in-place using a constant number of variables.

## Source

See [Solution.java](./Solution.java).
