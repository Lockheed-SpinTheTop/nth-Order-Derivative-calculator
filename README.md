# nth-Order-Derivative-calculator

# Introduction
This code allows you to find the nth order derivative of just about most monomials in calculus provided all coefficients/exponents are integers or fractional, like the fraction x/y where x &amp; y are both values.

This project is free and open source, provided you state my name wherever you use it, state it has been modified when you do as well as license any works made from this code under the GNU General Public License v3.0.

# How to use
If you wish to use this, clone the repository, make sure Python is installed on your device then run it via your terminal. You also may have noticed this line right here: sys.set_int_max_str_digits(250000). This means the maximum amount of digits in a string is 250,000, so if you want to change it, feel free to do so (Note: Python default is 4300 and setting it to 0 gives it no limit).

If you cannot understand how to enter the values, please look at the comments in my code. 

&nbsp;&nbsp;&nbsp;
<img width="937" height="765" alt="Screenshot 2026-12-20 at 11 16 51 AM" src="https://github.com/user-attachments/assets/e2728d95-411c-4f8a-85ef-f77815841891" />
&nbsp;&nbsp;&nbsp;

# Performance
The maximum derivative order is only limited by your hardware and Python's execution speed. To date, this calculator has achieved:

* **Massive Scale:** Successfully computed the **20,000th derivative** of $1,000x^{120,000}$, producing a **100,819-digit coefficient**.
* **Fast Execution:** Called, calculated, and printed a valid derivative in **7.1 microseconds**.
* **Instant Guard Clauses:** Called, validated, and printed an error response in **4.563 microseconds**.

&nbsp;&nbsp;&nbsp;
<img width="942" height="767" alt="Screenshot 2026-12-20 at 11 17 55 AM" src="https://github.com/user-attachments/assets/61321868-ace6-44a7-9712-808fa711bd43" />
&nbsp;&nbsp;&nbsp;
<img width="943" height="753" alt="Screenshot 2026-12-20 at 11 18 32 AM" src="https://github.com/user-attachments/assets/9eea9684-ac46-4e19-8e45-f4a33df4ec54" />
&nbsp;&nbsp;&nbsp;
<img width="943" height="750" alt="Screenshot 2026-12-20 at 11 19 12 AM" src="https://github.com/user-attachments/assets/227897c4-b3bd-44fa-9515-77d086370485" />
&nbsp;&nbsp;&nbsp;

All these performance images are from a separate file made specifically for testing the speed of the functions. For my record, the time is below.

<img width="877" height="751" alt="Screenshot 2026-12-20 at 11 30 15 AM" src="https://github.com/user-attachments/assets/6141d2a5-5d06-4ba8-bb95-eeec62365de5" />

Thank you.
