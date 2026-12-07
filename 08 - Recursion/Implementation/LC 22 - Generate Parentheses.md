
**Topic:** Recursion & Backtracking

**Question:** Given `n` pairs of parentheses, generate all combinations of well-formed parentheses.

**Logic:** Use backtracking to build strings of length `2 * n` character by character. At each step, branch independently to add `'('` (if `open < n`) or `')'` (if `close < n`), popping the character on return to backtrack. Once `current.length() == 2 * n`, validate the string using a stack (`isValid`) before adding it to `result`. *(Optimization note: pruning invalid branches early with `if (close < open)` eliminates the need for `isValid()` and a stack altogether).*

**Mistakes:**
- Popped from an empty stack in `isValid()` when encountering a leading `')'` -> caused runtime segfault. Must check `if (st.empty()) return false;` before `st.pop()`.
- Combined branching conditions into `if (open < n && close < n)` -> stopped adding closing brackets once `open` reached `n`. Must use two separate `if` blocks.
- Forgot `return;` inside the base case (`current.length() == 2 * n`) -> execution continued past base case.
- Used `result.push(current)` instead of `result.push_back(current)`, had a typo (`currrent`), and forgot `return result;` at the end of `generateParenthesis`.

```cpp
#include <stack>
class Solution {
public:
    bool isValid(string& current) {
        stack<char> st;
        for (auto x : current) {
            if (x == '(') {
                st.push('(');
            } else {
                if (st.empty()) return false; // Prevent popping from empty stack
                st.pop();
            }
        }
        return st.empty();
    }

    void backtrack(int open, int close, int n, string& current, vector<string>& result) {
        if (current.length() == 2 * n) {
            if (isValid(current)) {
                result.push_back(current); // vector uses push_back, not push
            }
            return; // Stop recursion at base case
        }

        // Separate 'if' blocks (not &&) so ')' can still be added when open == n
        if (open < n) {
            current.push_back('(');
            backtrack(open + 1, close, n, current, result);
            current.pop_back();
        }

        if (close < n) {
            current.push_back(')');
            backtrack(open, close + 1, n, current, result);
            current.pop_back();
        }
    }

    vector<string> generateParenthesis(int n) {
        vector<string> result;
        string current = "";
        backtrack(0, 0, n, current, result);
        return result;
    }
};
```

**TC:** O(n · 2^(2n)) | **SC:** O(n) (recursion stack & validation stack)





# LC 22 - Generate Parentheses (Optimal Pruning)

**Topic:** Recursion & Backtracking

**Question:** Given `n` pairs of parentheses, generate all combinations of well-formed parentheses.

**Logic:** Prune invalid branches *during* recursion instead of validating at the end. Track `open` and `close` counts: add `'('` whenever `open < n`, and add `')'` **only** when `close < open`. Because `close` never exceeds `open`, every generated string of length `2 * n` is guaranteed valid—eliminating the `O(n)` stack validation pass and pruning half the recursion tree.

**Mistakes:**
- Adding `')'` whenever `close < n` instead of `close < open` -> generates invalid prefixes like `")("` or `"())"`, forcing a post-generation `isValid()` check.
- Using `else if` instead of two independent `if` blocks -> prevents exploring both `'('` and `')'` branches from the same state.

```cpp
class Solution {
public:
    void backtrack(int open, int close, int n, string& current, vector<string>& result) {
        if (current.length() == 2 * n) {
            result.push_back(current); // Guaranteed valid, no stack check needed
            return;
        }

        if (open < n) {
            current.push_back('(');
            backtrack(open + 1, close, n, current, result);
            current.pop_back();
        }

        // Only close if there is an unmatched '(' waiting
        if (close < open) {
            current.push_back(')');
            backtrack(open, close + 1, n, current, result);
            current.pop_back();
        }
    }

    vector<string> generateParenthesis(int n) {
        vector<string> result;
        string current = "";
        backtrack(0, 0, n, current, result);
        return result;
    }
};
```

**TC:** O(4^n / sqrt(n)) (nth Catalan number) | **SC:** O(n) (recursion stack)