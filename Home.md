# Fermat's Little Theorem
Shows that something is definitely NOT prime
* 1 is not prime and should be given as an extra condition
* Goes from 1 to N-1. Not to N.
* x = 1 mod N is the same as x mod N = 1

# Carmichael Numbers
* Carmichael numbers have the ABILITY to pass when they shouldn't. But they do not always. You notice them most easily if your k is down at 1 or 2.

# Miller Rabin
More sophisticated test showing when something is probably prime.
Process
1. Do a^N-1 like in Fermat's
2. If answer is either 1 or -1 (mod N) then exponent a^N-1 by 1/2 and repeat. // Note -1 == N-1, AKA in Mod 6, -1 == 5
3. Else if answer isn't 1 or -1, then it is composite

Repeatedly take the square root of a number that is = 1(mod N).

## Premise (Miller Rabin)
If something is a prime number, then for all a, 1 <= a < N, doing this a^N-1 and then sequence of taking its square root will always result in either 1 or -1.

If something is a composite (EVEN CARMICHAEL'S!) at least 3/4 of the possible choices for 'a' will either:
1. Initial test will != 1 (just as in fermat)
2. or else the first number after the sequence of 1s will be something other than -1.