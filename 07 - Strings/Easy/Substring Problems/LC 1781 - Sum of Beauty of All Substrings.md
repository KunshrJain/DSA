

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