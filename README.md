package com.gqt.gqtcorejava.Strings;
import java.util.Scanner;

public class GlobalKnowledgeQuiz {

    // Colors
    static final String GREEN = "\u001B[32m";
    static final String RED = "\u001B[31m";
    static final String YELLOW = "\u001B[33m";
    static final String CYAN = "\u001B[36m";
    static final String RESET = "\u001B[0m";

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        // ================= QUIZ NAME =================
        System.out.println(GREEN + "========================================" + RESET);
        System.out.println(CYAN + "        GLOBAL KNOWLEDGE QUIZ GAME" + RESET);
        System.out.println(GREEN + "========================================" + RESET);

        // ================= PLAYER DETAILS =================
        System.out.print("Enter your name: ");
        String name = sc.nextLine();

        System.out.print("Enter your age: ");
        int age = sc.nextInt();
        sc.nextLine();

        System.out.print("Enter your city: ");
        String city = sc.nextLine();

        System.out.println("\nWelcome " + name + " (" + age + "), from " + city);
        System.out.println("Press Enter to start the quiz");
        sc.nextLine();
        System.out.println("\nRules:");
        System.out.println("- 10 Questions");
        System.out.println("- Two lifelines: Audience Poll and 50-50");
        System.out.println("- Each lifeline can be used only once");
        System.out.println("- No lifeline for 10th question");
        System.out.println("- Wrong answer ends the game\n");

        // ================= QUESTIONS =================
        String[] questions = {
                "1) What is the capital of India?",
                "2) Which planet is called the Red Planet?",
                "3) Who is the Father of the Indian Constitution?",
                "4) Which is the largest ocean?",
                "5) National animal of India?",
                "6) Which gas do humans breathe?",
                "7) Land of Rising Sun?",
                "8) Who invented telephone?",
                "9) Largest continent?",
                "10) Tallest mountain in the world?"
        };

        String[][] options = {
                {"1) Mumbai", "2) New Delhi", "3) Chennai", "4) Kolkata"},
                {"1) Earth", "2) Venus", "3) Mars", "4) Jupiter"},
                {"1) Gandhi", "2) B R Ambedkar", "3) Nehru", "4) Patel"},
                {"1) Indian", "2) Atlantic", "3) Arctic", "4) Pacific"},
                {"1) Lion", "2) Tiger", "3) Elephant", "4) Deer"},
                {"1) Oxygen", "2) Nitrogen", "3) Hydrogen", "4) Carbon"},
                {"1) China", "2) Japan", "3) Korea", "4) Thailand"},
                {"1) Edison", "2) Alexander Bell", "3) Newton", "4) Tesla"},
                {"1) Africa", "2) Europe", "3) Asia", "4) Australia"},
                {"1) K2", "2) Mount Everest", "3) Makalu", "4) Nanga Parbat"}
        };
        int[] correct = {2,3,2,4,2,1,2,2,3,2};
        int[] reward = {1000,2000,5000,10000,20000,40000,80000,160000,320000,1000000};

        boolean audienceUsed = false;
        boolean fiftyUsed = false;
        int totalMoney = 0;

        // ================= QUIZ LOOP =================
        for (int i = 0; i < 10; i++) {

            System.out.println(YELLOW + "\n----------------------------------------" + RESET);
            System.out.println(CYAN + questions[i] + RESET);

            for (int j = 0; j < 4; j++) {
                System.out.println(options[i][j]);
            }

            if (i < 9) {
                System.out.println(YELLOW + "5) Lifeline" + RESET);
            }

            while (true) {
                System.out.print("Select option: ");
                int choice = sc.nextInt();

                // ===== LIFELINE LOGIC =====
                if (choice == 5 && i < 9) {

                    if (audienceUsed && fiftyUsed) {
                        System.out.println(RED + "Lifelines are already used" + RESET);
                        continue;
                    }

                    System.out.println("\nLIFELINE MENU");
                    if (!audienceUsed)
                        System.out.println("1) Audience Poll");
                    if (!fiftyUsed)
                        System.out.println("2) 50-50");

                    System.out.print("Choose lifeline: ");
                    int life = sc.nextInt();

                    if (life == 1 && !audienceUsed) {
                        audienceUsed = true;
                        System.out.println("\nAudience Poll Result");
                        for (int k = 1; k <= 4; k++) {
                            if (k == correct[i])
                                System.out.println(k + " -> 60%");
                            else
                                System.out.println(k + " -> 10%");
                        }
                    }
                    else if (life == 2 && !fiftyUsed) {
                        fiftyUsed = true;
                        int wrong = (correct[i] % 4) + 1;
                        System.out.println("\n50-50 Options");
                        System.out.println(correct[i]);
                        System.out.println(wrong);
                    }
                    else {
                        System.out.println(RED + "Lifeline already used" + RESET);
                    }
                    continue;
                }

                // ===== ANSWER CHECK =====
                if (choice < 1 || choice > 4) {
                    System.out.println(RED + "Invalid option" + RESET);
                    continue;
                }

                if (choice == correct[i]) {
                    totalMoney += reward[i];
                    System.out.println(GREEN + "Congratulations! You gave the correct answer." + RESET);
                    System.out.println(GREEN + "You won a reward of : " + reward[i] + RESET);
                    System.out.println(CYAN + "Total Money: " + totalMoney + RESET);
                    break;
                } else {
                    System.out.println(RED + "Wrong answer" + RESET);
                    System.out.println("Game Over. You won " + totalMoney);
                    sc.close();
                    return;
                }
            }
        }

        System.out.println(GREEN + "\nCongratulations!" + RESET);
        System.out.println(GREEN + "Final Winning Amount: " + totalMoney + RESET);
        sc.close();
    }
}
# Mini-Project1
