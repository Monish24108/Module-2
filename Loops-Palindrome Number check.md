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
<img width="498" height="374" alt="image" src="https://github.com/user-attachments/assets/3c8fd8e2-faf0-40d4-9d27-5ce60e1daa8a" />

## Output
<img width="288" height="70" alt="image" src="https://github.com/user-attachments/assets/d4d6a4b2-c166-4efc-b20c-a12f79ed3927" />
<img width="232" height="60" alt="image" src="https://github.com/user-attachments/assets/55c306c3-8a83-4688-b07b-2dc79b68f7ee" />


## Result
