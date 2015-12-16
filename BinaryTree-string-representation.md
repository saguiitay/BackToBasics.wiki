The code provides 2 method to represent binary trees as test:

  * Simple representation, which saves the nodes in level order, and uses a `*` symbol for representing `null` values.
  * Compact representation, which marks leaf nodes with the `'` symbol (which means that we don't need to record 2 `null` values), and removes any trailing `*` symbols (since they don't affect the tree structure)

The following tree:
```
                    1
                  /   \
                 2     3
                / \     \
               4   5     0
              / \       /
             7   6     8
```

Can be saved as:

```
1 2 3 4 5 * 0 7 6 * * 8 * * * * * * *
```

Or in a compact format:

```
1 2 3 4 5' * 0 7' 6' 8'
```