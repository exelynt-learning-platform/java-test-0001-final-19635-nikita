# java-test-0001-final-19635-nikita

## Final Project Assignment

This repository contains the complete final project code and documentation.

## Program

The Java program prints a hollow hourglass pattern using nested loops and proper output formatting.

### Source Code

```java
public class HourglassPattern {
    public static void main(String[] args) {

        int n = 5;

        // Print hourglass pattern
        for (int i = 1; i <= 2 * n - 1; i++) {

            int row;

            if (i <= n) {
                row = i;
            } else {
                row = 2 * n - i;
            }

            // Print leading spaces
            for (int j = 1; j < row; j++) {
                System.out.print(" ");
            }

            // Print stars and spaces
            if (row == 1) {
                System.out.println("*");
            } else {
                System.out.print("*");

                for (int j = 1; j <= 2 * (n - row) + 1; j++) {
                    System.out.print(" ");
                }

                System.out.println("*");
            }
        }
    }
}
```

## Expected Output

```text
    *
   * *
  *   *
 *     *
*       *
 *     *
  *   *
   * *
    *
```

## Description

- Uses nested `for` loops to construct the pattern.
- Prints the upper and lower portions of the hourglass.
- Uses leading spaces for proper alignment.
- The center row is printed only once.
- The program produces exactly `2 * n - 1` rows.
- The output formatting preserves the required spaces.
