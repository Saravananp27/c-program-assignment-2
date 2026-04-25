# Cprogramming activity:
# Name: SARAVANAN P
# Reg No. 212224230253

## 1. Write a C program to traverse a 2D matrix and print the values until a negative number is found. Use break statement.
```
#include <stdio.h>
int main() 
{
    int a[3][3], i, j;
    for(i = 0; i < 3; i++)
    {
        for(j = 0; j < 3; j++)
        {
            scanf("%d", &a[i][j]);
        }
    }
    for(i = 0; i < 3; i++)
    {
        for(j = 0; j < 3; j++)
        {
            if(a[i][j] < 0)
            {
                break;
            }
            printf("%d ", a[i][j]);
        }

        if(j < 3)  
        {
            break;
        }
    }

    return 0;
}
```

# OUTPUT:
<img width="1919" height="1088" alt="image" src="https://github.com/user-attachments/assets/19ce3ced-aa2e-489d-836c-1b3a1ffa75ed" />

## 2. Write a C program to print the numbers from 1 to 100 but avoid printing multiples of 3 and number containing digit 5(5,15,25,35,..). Use continue in the program.
```
#include <stdio.h>

int main()
{
    int i;

    for(i = 1; i <= 100; i++)
    {
        if(i % 3 == 0 || i % 10 == 5 || i / 10 == 5)
            continue;

        printf("%d ", i);
    }

    return 0;
}
```

# OUTPUT:
<img width="1916" height="1078" alt="image" src="https://github.com/user-attachments/assets/2a19e6e6-8123-432b-a21e-6efc6bc232d6" />

## 3. Write a C program that performs division of two user inputs and uses goto  to handle errors like division by zero or invalid input by redirecting control for re-entry.
```
#include <stdio.h>

int main()
{
    int a, b;

start:
    printf("Enter two numbers: ");

    if(scanf("%d %d", &a, &b) != 2)
    {
        printf("Invalid input\n");
        while(getchar() != '\n');
        goto start;
    }

    if(b == 0)
    {
        printf("Division by zero not allowed\n");
        goto start;
    }

    printf("Result = %d", a / b);

    return 0;
}
```
# OUTPUT:
<img width="1918" height="1077" alt="image" src="https://github.com/user-attachments/assets/91d04e69-0560-45b9-b4f1-8907dcd073ea" />

## 4. Write a C program for a number guessing game where the loop continues for wrong guesses, breaks on a correct guess, and exits the program using return if the user enters -1.
```
#include <stdio.h>

int main()
{
    int guess;
    int secret = 7;

    while(1)
    {
        printf("Enter your guess: ");
        scanf("%d", &guess);

        if(guess == -1)
            return 0;

        if(guess == secret)
        {
            printf("Correct guess");
            break;
        }

        printf("Wrong guess\n");
    }

    return 0;
}
```
# OUTPUT:
<img width="1919" height="1086" alt="image" src="https://github.com/user-attachments/assets/da11f045-28ac-4c20-bdf0-398f2432d97c" />

## 5. Write a C program that iterates through an array and, within a loop, uses continue  to skip negative elements, break when a zero is encountered, and return to exit the program if an element greater than 100 is found, then print the resulting behavior for the array {10, -5, 20, 0, 150, 30}.
```
#include <stdio.h>

int main()
{
    int a[] = {10, -5, 20, 0, 150, 30};
    int i;

    for(i = 0; i < 6; i++)
    {
        if(a[i] < 0)
            continue;

        if(a[i] == 0)
            break;

        if(a[i] > 100)
            return 0;

        printf("%d ", a[i]);
    }

    return 0;
}
```
# OUTPUT:
<img width="1914" height="1065" alt="image" src="https://github.com/user-attachments/assets/e09ad57c-0959-42cf-8cce-a8efa7f87ecb" />



