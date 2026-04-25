### C PROGRAM ASSIGNMENT
## NAME: SARAVANAN P
## REG NO:212224230253

1. Write a C program to traverse a 2D matrix and print the values until a negative number is found. Use break statement.
   ```
   #include <stdio.h>

   int main() {
    int rows, cols;
    
    printf("Enter number of rows: ");
    scanf("%d", &rows);
    
    printf("Enter number of columns: ");
    scanf("%d", &cols);

    int matrix[rows][cols];

  
    printf("Enter matrix elements:\n");
    for(int i = 0; i < rows; i++) {
        for(int j = 0; j < cols; j++) {
            scanf("%d", &matrix[i][j]);
        }
    }

    printf("Matrix values until negative number is found:\n");

    int found = 0;

    for(int i = 0; i < rows; i++) {
        for(int j = 0; j < cols; j++) {
            if(matrix[i][j] < 0) {
                found = 1;
                break;   
            }
            printf("%d ", matrix[i][j]);
        }

        if(found == 1) {
            break; 
        }
    }

    return 0;
}
```
## output
<img width="1916" height="1188" alt="image" src="https://github.com/user-attachments/assets/3243d366-ccd5-4636-921b-4942086948f1" />


