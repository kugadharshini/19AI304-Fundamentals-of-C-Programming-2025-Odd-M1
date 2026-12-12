# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M1
# IAPR-1- Module 1 - FoC
## 1. Implementation of basic C programs using Literals,Consonants, Variables, Data types.
## 2. Implementation of different categories of operators.
# Ex.No:1
  Build a C program to demonstrate the usage of different types of literals: integer, float, character, and string.  
# Date : 
# Aim:
To build a C program that prints integer, float,character, and string literals on the console using the printf() function.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Inside the main() function, use printf() to display each literal along with its size in bytes using sizeof() :
  
   3.1 Integer literal (e.g., 10) using `%d`
   
   3.2 Float literal (e.g., 3.14) using `%f`
   
   3.3 Character literal (e.g., 'A') using `%c`
   
   3.4 String literal (e.g., "Hello C") using `%s`
   
### Step 4: 
   Stop
# Program:
#include <stdio.h>

int main(void) {
    int dec = 42;
    int oct = 052;
    int hex = 0x2A;
    unsigned int u = 100U;
    long big = 100000L;
    long long huge = 9000000000LL;

    double pi = 3.14159;
    double sci = 6.022e23;
    float half = 0.5f;
    long double precise = 2.718281828459045L;

    char letter = 'A';
    char newline = '\n';
    char hex_char = '\x41';

    const char *greeting = "Hello, C!";
    const char *joined = "Adjacent " "strings " "concatenate.";

    printf("Integers: dec=%d, oct=%d (0%o), hex=%d (0x%X)\n",
           dec, oct, oct, hex, hex);
    printf("Suffixes: u=%u, big=%ld, huge=%lld\n", u, big, huge);

    printf("Floats: pi=%.5f, sci=%.3e, half=%.1f, precise=%.12Lf\n",
           pi, sci, half, precise);

    printf("Chars: letter=%c (code %d), hex_char=%c%c",
           letter, letter, hex_char, newline);

    printf("Strings: %s | %s\n", greeting, joined);
    return 0;
}
# Output:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/07420311-d1e6-401d-8476-170ebab94d98" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:2
  Build a C program to display the value of a macro constant and a constant variable.
# Date : 
# Aim:
  To build a C program that demonstrates the use of macro constants and constant variables.
# Algorithm:
### Step 1:
  Start  
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Define a macro constant `PI` with value `3.14159` using `#define`.
### Step 4: 
   Inside `main()`:
   
   4.1 Declare a constant integer variable `DAYS`
   
   4.2 Initialize it with the value `7`
   
### Step 5:  
  Use `printf()` to display the values of `PI` and `DAYS`.     
### Step 6:  
  Stop
# Program:
#include <stdio.h>

#define MAX_USERS 100

int main(void) {
    const int min_users = 5;

    printf("Macro constant: %d\n", MAX_USERS);
    printf("Constant variable: %d\n", min_users);
    return 0;
}
# Output:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/d1303c9c-7084-4c82-953a-a2a56a7ea9f8" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:3
  Build a C program to demonstrate the use of different data types such as int, float, double, and char, and display their values using printf().
# Date : 
# Aim:
  To build a C program that declares variables of various data types—integer, float, double, and character—initializes them, and prints their values on the screen.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Inside main(), declare and initialize variables of types int, float, double, and char.
### Step 4: 
   Display their values using printf().
### Step 5:    
   Stop
# Program:
#include <stdio.h>

int main(void) {
    int count = 25;
    float price = 19.5f;
    double distance = 12345.6789;
    char grade = 'A';

    printf("int: %d\n", count);
    printf("float: %.2f\n", price);
    printf("double: %.4lf\n", distance);
    printf("char: %c\n", grade);
    return 0;
}
# Output:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/0360fb02-c0e4-455d-8fcb-14b3f43051fa" />

# Result: 

# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:4
  Build a C program to perform arithmetic and bitwise operations on two integers entered by the user. The program should display: Arithmetic operations: addition, subtraction, multiplication, division, and remainder. Bitwise operations: AND, OR, XOR, left shift, right shift, and NOT.
# Date : 
# Aim:
  To build a C program that takes two integers as input and demonstrates the arithmetic and bitwise operations, displaying the results of each operation.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare two integer variables a and b.
### Step 4: 
   Prompt the user to enter two integers and read the input using scanf().
### Step 5:    
   Perform arithmetic operations on a and b:
   #### Sum (a + b)
   #### Difference (a - b)
   #### Product (a * b)
   #### Quotient (a / b)
   #### Remainder (a % b)
### Step 6: 
  Perform bitwise operations on a and b:
  #### AND (a &amp; b)
  #### OR (a | b)
  #### XOR (a ^ b)
  #### Left shift (a << b)
  #### Right shift (a >> b)
  #### Bitwise NOT of a (~a) and b (~b)
### Step 7:   
  Display the results of all operations using printf().
### Step 8:   
  Stop
# Program:
#include <stdio.h>

int main(void) {
    int a, b;

    printf("Enter two integers: ");
    if (scanf("%d %d", &a, &b) != 2) {
        printf("Invalid input.\n");
        return 1;
    }

    printf("\nArithmetic operations:\n");
    printf("Addition (%d + %d) = %d\n", a, b, a + b);
    printf("Subtraction (%d - %d) = %d\n", a, b, a - b);
    printf("Multiplication (%d * %d) = %d\n", a, b, a * b);
    if (b != 0) {
        printf("Division (%d / %d) = %d\n", a, b, a / b);
        printf("Remainder (%d %% %d) = %d\n", a, b, a % b);
    } else {
        printf("Division = undefined (divisor is 0)\n");
        printf("Remainder = undefined (divisor is 0)\n");
    }

    printf("\nBitwise operations:\n");
    printf("AND (%d & %d) = %d\n", a, b, a & b);
    printf("OR (%d | %d) = %d\n", a, b, a | b);
    printf("XOR (%d ^ %d) = %d\n", a, b, a ^ b);

    if (b >= 0 && b < (int)(sizeof(int) * 8)) {
        printf("Left shift (%d << %d) = %u\n", a, b, (unsigned int)a << b);
        printf("Right shift (%d >> %d) = %d\n", a, b, a >> b);
    } else {
        printf("Left shift = skipped (shift count out of range)\n");
        printf("Right shift = skipped (shift count out of range)\n");
    }

    printf("NOT (~%d) = %d\n", a, ~a);
    printf("NOT (~%d) = %d\n", b, ~b);
    return 0;
}

# Output:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/54a5e34f-02df-456a-b761-30563126d065" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:5
  Develop a C program to check whether a given character is a vowel, consonant, digit, or special symbol using the ternary operator.
# Date : 
# Aim:
  To develop and implement a C program that classifies a character as a vowel, consonant, digit, or special symbol using the ternary operator.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Input a character ch from the user.
### Step 4: 
   Check if ch is a digit ('0' to '9').
   
   If true → Print "Digit" → Go to Step 8.
   
   If false → Go to Step 5.
   
### Step 5:    
   Check if ch is an alphabet letter ('A' - 'Z' or 'a' – 'z').
   
   If true → Go to Step 6.
   
   If false → Go to Step 7.
   
### Step 6: 
   Check if ch is a vowel (a, e, i, o, u or A, E, I, O, U).
   
   If true → Print "Vowel" → Go to Step 8.
   
   If false → Print "Consonant" → Go to Step 8.
   
### Step 7:   
   Print "Special Symbol".
### Step 8:   
  Stop
# Program:
#include <stdio.h>

int main(void) {
    char ch;

    printf("Enter a character: ");
    if (scanf(" %c", &ch) != 1) {
        printf("Invalid input.\n");
        return 1;
    }

    int is_lower = (ch >= 'a' && ch <= 'z');
    int is_upper = (ch >= 'A' && ch <= 'Z');
    int is_vowel = (ch == 'a' || ch == 'e' || ch == 'i' || ch == 'o' || ch == 'u' ||
                    ch == 'A' || ch == 'E' || ch == 'I' || ch == 'O' || ch == 'U');
    int is_digit = (ch >= '0' && ch <= '9');

    const char *category = is_vowel
        ? "Vowel"
        : (is_lower || is_upper)
            ? "Consonant"
            : is_digit
                ? "Digit"
                : "Special symbol";

    printf("'%c' is a %s.\n", ch, category);
    return 0;
}

# Output:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/53914115-8c2e-48c9-ae8a-8ae4f80382e8" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


