
**Topic:** Stack and Queue

**Question:** Remove the outermost parentheses of every primitive valid parentheses substring.

**Logic:** Track `depth`. On `(`, add to result only if `depth > 0`, then `depth++`. On `)`, `depth--` first, then add to result only if `depth > 0`.

**Mistakes:**
- Order matters: for `(`, check `depth > 0` before incrementing; for `)`, decrement before checking `depth > 0`.
- Used a stack first — unnecessary; an integer `depth` is O(1) space.

```cpp
class Solution {
public:
    string removeOuterParentheses(string s) {
        string r;
        int depth = 0;
        for (char c : s) {
            if (c == '(') {
                if (depth > 0) r += c;  // check BEFORE incrementing
                depth++;
            } else {
                depth--;                 // decrement BEFORE checking
                if (depth > 0) r += c;
            }
        }
        return r;
    }
};
```

**TC:** O(n) | **SC:** O(1) aux (O(n) for result)


