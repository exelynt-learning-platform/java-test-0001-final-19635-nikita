# java-test-0001-final-19635-nikita

## Final Project Assignment

This repository contains the complete final project code and documentation.

## Program

The Java program prints a hollow hourglass pattern using loop structures and proper output formatting.

### Source Code

```java
public class HourglassPattern {
    public static void main(String[] args) {

        int n = 5;

        // Upper half
        for (int i = 1; i <= n; i++) {

            // Print leading spaces
            for (int j = 1; j < i; j++) {
                System.out.print(" ");
            }

            if (i == 1) {
                System.out.println("*");
            } else {
                System.out.print("*");

                // Print spaces between stars
                for (int j = 1; j <= 2 * (n - i) + 1; j++) {
                    System.out.print(" ");
                }

                System.out.println("*");
            }
        }

        // Lower half
        for (int i = n; i >= 1; i--) {

            // Print leading spaces
            for (int j = 1; j < i; j++) {
                System.out.print(" ");
            }

            if (i == 1) {
                System.out.println("*");
            } else {
                System.out.print("*");

                // Print spaces between stars
                for (int j = 1; j <= 2 * (n - i) + 1; j++) {
                    System.out.print(" ");
                }

                System.out.println("*");
            }
        }
    }
}


**Expected Output**

```text
    *
   * *
  *   *
 *     *
*       *
*       *
 *     *
  *   *
   * *
    *
