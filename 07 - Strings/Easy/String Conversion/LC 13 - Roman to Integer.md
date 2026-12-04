

**Topic:** Strings

**Question:** Convert a Roman numeral string to an integer.

**Logic:** Map each Roman char to its value. Iterate left to right — if current value is less than the next value, subtract it; otherwise add it.

**Mistakes:**
- Named the `unordered_map` as `map`, which collides with `std::map`. Name it `roman`.

```cpp
class Solution {
public:
    int romanToInt(string s) {
        unordered_map<char, int> roman = {  // do NOT name this "map" — collides with std::map
            {'I', 1}, {'V', 5}, {'X', 10}, {'L', 50},
            {'C', 100}, {'D', 500}, {'M', 1000}
        };
        int result = 0;
        for (int i = 0; i < s.length(); i++) {
            if (i < s.length() - 1 && roman[s[i]] < roman[s[i + 1]])
                result -= roman[s[i]];
            else
                result += roman[s[i]];
        }
        return result;
    }
};
```

**TC:** O(n) | **SC:** O(1) (map has constant 7 entries)

