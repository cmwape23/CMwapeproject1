/*
 * Class: CMSC203 
 * Instructor: Professor Khandan Monshi
 * Description: ESP Game that tests the user's ability to guess randomly chosen colors
 * Due: 09/17/2025
 * Platform/compiler: [Eclipse / IntelliJ / Command Line javac]
 *
 * I pledge that I have completed the programming assignment independently.
 * I have not copied the code from a student or any source.
 * I have not given my code to any student.
 *
 * Print your Name here: Mwape Chisenga
 */

import java.io.File;
import java.io.FileNotFoundException;
import java.io.PrintWriter;
import java.util.Random;
import java.util.Scanner;

public class ESPGame {
    public static void main(String[] args) throws FileNotFoundException {
        final String FILE_NAME = "colors.txt";
        final int TOTAL_COLORS = 16;

        Scanner input = new Scanner(System.in);
        Random rand = new Random();

        boolean playAgain = true;
        while (playAgain) {
            // Menu
            System.out.println("CMSC203 Assignment1: Test your ESP skills!");
            System.out.println("1. Display first 16 colors");
            System.out.println("2. Display first 10 colors");
            System.out.println("3. Display first 5 colors");
            System.out.println("4. Exit program");
            System.out.print("Enter the option: ");

            int option = input.nextInt();
            input.nextLine(); // consume newline

            if (option == 4) {
                // Exit and collect details
                System.out.print("\nEnter your name: ");
                String username = input.nextLine();
                System.out.print("Describe yourself: ");
                String description = input.nextLine();
                System.out.print("Due Date (MM/DD): ");
                String dueDate = input.nextLine();

                PrintWriter writer = new PrintWriter("EspGameResults.txt");
                writer.println("Game Over");
                writer.println("Due Date: " + dueDate);
                writer.println("Username: " + username);
                writer.println("User Description: " + description);
                writer.close();

                System.out.println("\nGame Over");
                System.out.println("Due Date: " + dueDate);
                System.out.println("Username: " + username);
                System.out.println("User Description: " + description);
                break;
            }

            // How many colors to display
            int maxColors = (option == 1) ? 16 : (option == 2) ? 10 : 5;

            // Load colors from file
            Scanner fileReader = new Scanner(new File(FILE_NAME));
            String[] colors = new String[TOTAL_COLORS];
            int index = 0;
            while (fileReader.hasNext() && index < TOTAL_COLORS) {
                colors[index] = fileReader.next();
                index++;
            }
            fileReader.close();

            // Show colors
            System.out.println("\nColors from file:");
            for (int i = 0; i < maxColors; i++) {
                System.out.println((i + 1) + " " + colors[i]);
            }

            // Play 3 rounds
            int correctGuesses = 0;
            for (int round = 1; round <= 3; round++) {
                System.out.println("\nRound " + round);
                System.out.println("I am thinking of a color...");
                System.out.print("Enter your guess: ");
                String guess = input.nextLine().trim();

                int randomIndex = rand.nextInt(maxColors);
                String chosenColor = colors[randomIndex];
                System.out.println("I was thinking of " + chosenColor + ".");

                if (guess.equalsIgnoreCase(chosenColor)) {
                    correctGuesses++;
                }
            }

            System.out.println("\nGame Over");
            System.out.println("You guessed " + correctGuesses + " out of 3 colors correctly.\n");

            // Ask to continue
            System.out.print("Would you like to continue a Game? Type Yes/No: ");
            String again = input.nextLine();
            playAgain = again.equalsIgnoreCase("Yes");
        }

        input.close();
    }
}
