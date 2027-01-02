# Java Solution

## Approach: Two Pointers

- Maintain `k) as the next write position.
- Keep the first two values automatically.
- For each later value, compare it with `nums[k - 2]`.
- Write it only when it differs, ensuring no value appears more than twice.
- Return `k).

## Complexity

- **Time:** O(n)
- **Auxiliary space:** O(1)

## Source

[Solution.java](./Solution.java)
