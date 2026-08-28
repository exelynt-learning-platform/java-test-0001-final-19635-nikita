# java-test-0001-final-19635-nikita
Final Project Assignment - This repository contains the complete final project code and documentation.
public class HourglassPattern {
    public static void main(String[] args) {

        int n = 5;

        // Upper half
        for (int i = 1; i <= n; i++) {

            // Spaces
            for (int j = 1; j < i; j++) {
                System.out.print(" ");
            }

            // Stars and spaces
            if (i == 1) {
                System.out.println("*");
            } else {
                System.out.print("*");

                for (int j = 1; j <= 2 * (n - i) + 1; j++) {
                    System.out.print(" ");
                }

                System.out.println("*");
            }
        }

        // Lower half
        for (int i = n; i >= 1; i--) {

            // Spaces
            for (int j = 1; j < i; j++) {
                System.out.print(" ");
            }

            // Stars and spaces
            if (i == 1) {
                System.out.println("*");
            } else {
                System.out.print("*");

                for (int j = 1; j <= 2 * (n - i) + 1; j++) {
                    System.out.print(" ");
                }

                System.out.println("*");
            }
        }
    }
}

# Expected output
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
