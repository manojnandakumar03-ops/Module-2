## Loops in Python: Palindrome Number Checker

## 🎯 Aim
To write a Python program that checks whether a given number is a **palindrome** using loops.

## 🧠 Algorithm
1. Get input from the user and assign it to a variable `num`.
2. Assign the value of `num` to a temporary variable `temp`.
3. Initialize a variable `rev` to 0 (used to store the reversed number).
4. Use a `while` loop to reverse the digits:
   - While `temp > 0`:
     - `rev = (10 * rev) + temp % 10`
     - `temp = temp // 10`
5. After the loop, compare `rev` with `num`:
   - If equal, print that the number is a palindrome.
   - Else, print that it is not a palindrome.



## 🧾 Program
<img width="620" height="532" alt="Screenshot 2026-12-12 230745" src="https://github.com/user-attachments/assets/37b660be-9f9f-4419-a5d4-f9e0bdba1624" />

## Output
<img width="380" height="77" alt="Screenshot 2026-12-12 230750" src="https://github.com/user-attachments/assets/e7d3e193-3226-4fd7-9972-482f76aa00be" />

## Result
Thus, the Python program to check whether a given number is a palindrome using loops has been written, executed successfully, and the output was verified.
