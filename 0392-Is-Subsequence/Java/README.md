# Java — Is Subsequence

## Approach

The solution uses two pointers:

- `i` points to the next character to match in `s`.
- `j` scans through `t`.

When `s.charAt(i)` equals `t.charAt(j)`, increment `i`. Increment `j` on every iteration. At the end, `s` is a subsequence exactly when `i == s.length()`.

## Complexity

- **Time:** O(|t|) — each character in `t` is visited at most once.
- **Auxiliary Space:** O(1) — only two integer pointers are used.

## Source

See [Solution.java](./Solution.java).
