


# LC 13 - Roman to Integer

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




# LC 8 - String to Integer (atoi)

**Topic:** Strings

**Question:** Convert a string to a 32-bit signed integer following atoi rules; clamp to INT_MAX / INT_MIN on overflow.

**Logic:** Skip leading whitespace → read one optional sign → read digits. Before each `result = result * 10 + digit`, check overflow. Stop at first non-digit.

**Mistakes:**
- Didn't break/stop the loop on invalid signs or characters.
- Missed the overflow check entirely — must check `INT_MAX / 10` bounds BEFORE multiplying.
- Overflow check must run **before** `result * 10 + digit`, not after.

```cpp
class Solution {
public:
    int myAtoi(string s) {
        int i = 0, n = s.length();
        while (i < n && s[i] == ' ') i++;          // skip whitespace

        int sign = 1;
        if (i < n && (s[i] == '-' || s[i] == '+')) {
            if (s[i] == '-') sign = -1;
            i++;
        }

        int result = 0;
        while (i < n && isdigit(s[i])) {
            int digit = s[i] - '0';
            // overflow check MUST come BEFORE result * 10 + digit
            if (result > INT_MAX / 10 || (result == INT_MAX / 10 && digit > 7))
                return (sign == 1) ? INT_MAX : INT_MIN;
            result = result * 10 + digit;
            i++;
        }
        return result * sign;
    }
};
```

**TC:** O(n) | **SC:** O(1)