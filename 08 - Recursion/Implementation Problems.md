# LC 50 - Pow(x, n)

**Topic:** Math & Recursion

**Question:** Implement `pow(x, n)` which calculates `x` raised to the power `n`.

**Logic:** Recursive binary exponentiation. `x^n = (x^(n/2))^2` if `n` is even, and `(x^(n/2))^2 * x` if `n` is odd. Base case is `n == 0` returning `1`. For negative `n`, invert `x` to `1/x` and make `n` positive. 

**Mistakes:**
- Base case missing for `n == 0` and `n < 0` -> caused infinite recursion.
- Decrementing `n` linearly (`x * helper(x, n-1)`) -> O(n) time and stack overflow/TLE. Must halve `n/2` instead.
- Forgot that `-INT_MIN` overflows `int` -> must cast `n` to `long long` before negating.
- Declared `half` as `long long` instead of `double` -> truncated fractional values to `0`.
- Used standard `double` -> failed precision test case (1.6 billion multiplications amplified rounding errors). Upgraded to `long double`.

```cpp
class Solution {
public:
    // Use long double for higher precision over massive multiplications
    long double helper(long double x, long long n) {
        if(n == 0) return 1;
        long double half = helper(x, n / 2); // MUST be double/long double, not long long
        if(n % 2 == 0) return half * half;
        else return half * half * x;
    }
    
    double myPow(double x, int n) {
        long long N = (long long)n; // -INT_MIN overflows int
        long double base = x; 
        
        if(N < 0){
            base = 1.0L / base; 
            N = -N;
        }
        
        return (double)helper(base, N);
    }
};
```

**TC:** O(log |n|) | **SC:** O(log |n|) (recursion stack)




