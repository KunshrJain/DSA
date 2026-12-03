# LC 5 - Longest Palindromic Substring

**Topic:** Strings

**Question:** Return the longest palindromic substring in `s`.

**Logic:** Expand around center. Try all `2n - 1` centers (odd centers at `i, i` and even centers at `i, i+1`). Expand outward while `s[l] == s[r]`. Track the longest valid window.

**Mistakes:**
- Only checking odd-length centers (single char). Must check even-length centers (`i, i+1`) too.
- Off-by-one when extracting the string: the valid length is `r - l - 1`, and the start index is `l + 1`.

```cpp
class Solution {
public:
    string longestPalindrome(string s) {
        int n = s.length(), bestStart = 0, bestLen = 0;

        for (int i = 0; i < n; i++) {
            // Odd-length centers: (i, i)
            int l = i, r = i;
            while (l >= 0 && r < n && s[l] == s[r]) { l--; r++; }
            if (r - l - 1 > bestLen) {          // r-l-1 is the valid palindrome length
                bestLen = r - l - 1;
                bestStart = l + 1;              // l+1 because l overshot by 1
            }

            // Even-length centers: (i, i+1)  <-- DO NOT FORGET THIS CASE
            l = i; r = i + 1;
            while (l >= 0 && r < n && s[l] == s[r]) { l--; r++; }
            if (r - l - 1 > bestLen) {
                bestLen = r - l - 1;
                bestStart = l + 1;
            }
        }
        return s.substr(bestStart, bestLen);
    }
};
```

**TC:** O(n²) | **SC:** O(1)


