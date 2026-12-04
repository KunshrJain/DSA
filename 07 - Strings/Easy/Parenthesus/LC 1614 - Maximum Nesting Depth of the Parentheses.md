
**Topic:** Stack and Queue

**Question:** Return the maximum nesting depth of a valid parentheses string.

**Logic:** Keep a running `depth`; increment on `(`, decrement on `)`. Update `maxDepth` right after incrementing.

**Mistakes:**
- Updated max before incrementing — must update after `++depth` on `(`.
- If using `stack.size()`, cast to `int` because it returns `size_t`.

```cpp
class Solution {
public:
    int maxDepth(string s) {
        int depth = 0, maxDepth = 0;
        for (char c : s) {
            if (c == '(') {
                depth++;
                maxDepth = max(maxDepth, depth);  // update AFTER incrementing
            } else if (c == ')') {
                depth--;
            }
        }
        return maxDepth;
    }
};
```

**TC:** O(n) | **SC:** O(1)