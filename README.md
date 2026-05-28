#include <stdio.h>

int main() {
    float a, b;
    char c;

    printf("Simple Calculator\n");
    printf("Enter first number: ");
    scanf("%f", &a);

    printf("Enter operator (+, -, *, /): ");
    scanf(" %c", &c);

    printf("Enter second number: ");
    scanf("%f", b);

    if(c == '+') {
        printf("Result = %.2f\n", a + b);
    }
    else if(c == '-') {
        printf("Result = %.2f\n", a - b);
    }
    else if(c == '*') {
        printf("Result = %.2f\n", a * b);
    }
    else if(c == '/') {
        if(b != 0) {
            printf("Result = %.2f\n", a / b);
        } else {
            printf("Error! Division by zero.\n");
        }
    }
    else {
        printf("Invalid Operator!\n");
    }

    return 0;
}
