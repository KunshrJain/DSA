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


# LC 1781 - Sum of Beauty of All Substrings

**Topic:** Strings

**Question:** Beauty = max char freq − min char freq (among present chars). Return sum of beauty over all substrings.

**Logic:** Fix start `i`, extend `j` and maintain `freq[26]` for `s[i..j]`. For each `j`, scan 26 letters to find max and min (only over `freq > 0`) and add `max − min`. Reset freq for each new `i`. O(n² · 26) is fine for n ≤ 500.

**Mistakes:**
- Forgot to reset `freq` array for each new starting index `i`.
- Counted min over zero-frequency chars (must skip `freq[k] == 0` — "least frequent" = least among *present* chars).
- Single-char substring beauty is **0**, not 1 (max == min).

```cpp
class Solution {
public:
    int beautySum(string s) {
        int n = s.length(), total = 0;
        for (int i = 0; i < n; i++) {
            int freq[26] = {0};              // MUST reset per starting index
            for (int j = i; j < n; j++) {
                freq[s[j] - 'a']++;
                int mx = 0, mn = INT_MAX;
                for (int k = 0; k < 26; k++) {
                    if (freq[k] > 0) {       // skip absent chars, else mn stays 0
                        mx = max(mx, freq[k]);
                        mn = min(mn, freq[k]);
                    }
                }
                total += mx - mn;
            }
        }
        return total;
    }
};
```

**TC:** O(n² · 26) ≈ O(n²) | **SC:** O(1)