# Fermat's Little Theorem
Shows that something is definitely NOT prime
* 1 is not prime and should be given as an extra condition
* Goes from 1 to N-1. Not to N.
* x = 1 mod N is the same as x mod N = 1

# Carmichael Numbers
* Carmichael numbers have the ABILITY to pass when they shouldn't. But they do not always. You notice them most easily if your k is down at 1 or 2.

# Miller Rabin
More sophisticated test showing when something is probably prime.

## Premise (Miller Rabin)
If something is a prime number, then for all a, 1 <= a < N, doing this a^N-1 and then sequence of taking its square root will always result in either 1 or -1.

If something is a composite (EVEN CARMICHAEL'S!) at least 3/4 of the possible choices for 'a' will either:
1. Initial test will != 1 (just as in fermat)
2. or else the first number after the sequence of 1s will be something other than -1.

## Process
1. Randomly select an a; 1 <= a < N
2. If a^N-1 != 1 || -1, then it fails. // -1 shouldn't show up immediately, but I think we're good to check it every time.
3. If == 1 && N-1 value can still be halved as an integer. then (a^N-1)^1/2 // take square root
4. Repeat step 2 and 3 until...
  1. If N-1 CAN be halved && != 1 || -1, then fails.
  2. If N-1 CANNOT be halved, you're at the end! Success. (Doesn't matter if != 1 || -1 on this last step.)