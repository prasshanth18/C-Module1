# Conditional Statements: ASCII Value Printer in C

## Aim
To write a C program that prints the ASCII value of the characters 'a', 'z', 'A', or 'Z' using a switch statement. If any other character is entered, the program prompts the user to enter a valid alphabet.

## Algorithm
1.Declare a variable ch of type char.

2.Read a character from the user.

3. Use a switch statement to check if ch is 'a', 'A', 'z', or 'Z'.

4. If ch matches any of these cases, print its ASCII value using the printf function with %d format specifier.

## Program
ch = input("Enter a character: ")

if ch == 'a' or ch == 'A' or ch == 'z' or ch == 'Z':
    print("ASCII value is:", ord(ch))
else:
    print("Enter a valid alphabet")

## Output  
<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/eeafca02-f07e-4f5b-a847-12aa4119f242" />


## Result
Thus the above program has been executed successfully
