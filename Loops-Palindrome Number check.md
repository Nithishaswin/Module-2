## Loops in Python: Palindrome Number Checker

## 🎯 Aim
To write a Python program that checks whether a given number is a **palindrome** using loops.

## 🧠 Algorithm
1. Get input from the user and assign it to a variable `num`.
2. Initialize an empty string `rev` (used to store the reversed number).
3. Use a `for` loop to go through each digit of `num`:
   - Add the digit to the **front** of `rev`: `rev = digit + rev`
4. After the loop, compare `rev` with `num`:
   - If equal, print that the number is a palindrome.
   - Else, print that it is not a palindrome.

## 🧾 Program

```python
num = input("Enter the number: ")
rev = ""

for digit in num:
    rev = digit + rev

if rev == num:
    print("The number is a palindrome")
else:
    print("The number is not a palindrome")
```

## Output

**Run 1:**
```
Enter the number: 121
The number is a palindrome
```

**Run 2:**
```
Enter the number: 123
The number is not a palindrome
```

## Result
Thus, the Python program to check whether a given number is a palindrome using a `for` loop was written and executed successfully, and the output was verified.
