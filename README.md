# nth-Order-Derivative-calculator
This code allows you to find the nth order derivative of just about most monomials in calculus provided all coefficients/exponents are integers or fractional, like the fraction x/y where x &amp; y are both values.

This project is free and open source, provided you state my name wherever you use it, state it has been modified when you do as well as license any works made from this code under the GNU General Public License v3.0.

If you wish to use this, clone the repository, make sure Python is installed on your device then run it via your terminal. You also may have noticed this line right here: sys.set_int_max_str_digits(250000). This means the maximum amount of digits in a string is 250,000, so if you want to change it, feel free to do so (Note: Python default is 4300 and setting it to 0 gives it no limit).

Lastly, there are many capabilities of this code. The derivative order itself is only limited by your hardware and the speed of Python running the code, as to date it has successfully correctly run the 10,000th derivative of 1,000x^110,000 resulting in a 50,214 digit coefficient, the fastest it has actually called, run and printed a calculation is 7.1 microseconds, and the fastest it has ever called, hit a guard clause, and printed the response to date is 4.563 microseconds.

Thank you.
