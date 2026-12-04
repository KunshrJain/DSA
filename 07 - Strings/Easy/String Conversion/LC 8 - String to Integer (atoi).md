

**Topic:** Strings

**Question:** Convert a string to a 32-bit signed integer following atoi rules; clamp to INT_MAX / INT_MIN on overflow.

**Logic:** Skip leading whitespace → read one optional sign → read digits. Before each `result = result * 10 + digit`, check overflow. Stop at first non-digit.

**Mistakes:**

- Didn't break/stop the loop on invalid signs or characters.
- Missed the overflow check entirely — must check `INT_MAX / 10` bounds BEFORE multiplying.
- Overflow check must run **before** `result * 10 + digit`, not after.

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

**TC:** O(n) | **SC:** O(1)