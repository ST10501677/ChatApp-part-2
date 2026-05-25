/*
 * Click nbfs://nbhost/SystemFileSystem/Templates/Licenses/license-default.txt to change this license
 */

package com.mycompany.chatapp;

/**
 *
 * @author njabu
 */

import java.util.Random;
import java.util.Scanner;
import java.io.FileWriter;
import java.io.IOException;

public class ChatApp {

    public static void main(String[] args) {

        Scanner input = new Scanner(System.in);

        // FIRST NAME
        System.out.print("Enter first name : ");
        String name = input.nextLine();

        // LAST NAME
        System.out.print("Enter last name : ");
        String lastname = input.nextLine();

        // Username
        System.out.print("\nEnter a username: ");
        String username = input.nextLine();

        boolean isValid = false;

        if (username != null) {

            // Conditions : Username must contain an _ and no longer than 5 characters
            boolean hasUnderscore = username.contains("_");
            boolean usernameLength = username.length() <= 5;

            isValid = hasUnderscore && usernameLength;
        }

        if (isValid) {

            System.out.println("Username successfully captured.");

        } else {

            System.out.println("Username is not correctly formatted; please ensure it contains an underscore and is no more than 5 characters.");
        }

        // Password
        System.out.print("\nEnter a password: ");
        String password = input.nextLine();

        boolean isStrong = false;

        if (password != null) {

            // Conditions : password >= 8 , must contain a special character and must contain a Capital letter

            boolean passwordLength = password.length() >= 8;

            boolean hasUppercase =
                    password.contains("A") || password.contains("B") || password.contains("C") ||
                    password.contains("D") || password.contains("E") || password.contains("F") ||
                    password.contains("G") || password.contains("H") || password.contains("I") ||
                    password.contains("J") || password.contains("K") || password.contains("L") ||
                    password.contains("M") || password.contains("N") || password.contains("O") ||
                    password.contains("P") || password.contains("Q") || password.contains("R") ||
                    password.contains("S") || password.contains("T") || password.contains("U") ||
                    password.contains("V") || password.contains("W") || password.contains("X") ||
                    password.contains("Y") || password.contains("Z");

            boolean hasNumber =
                    password.contains("0") || password.contains("1") || password.contains("2") ||
                    password.contains("3") || password.contains("4") || password.contains("5") ||
                    password.contains("6") || password.contains("7") || password.contains("8") ||
                    password.contains("9");

            boolean hasSpecial =
                    password.contains("!") || password.contains("@") || password.contains("#") ||
                    password.contains("$") || password.contains("%") || password.contains("^") ||
                    password.contains("&") || password.contains("*");

            isStrong = passwordLength && hasUppercase && hasNumber && hasSpecial;
        }

        if (isStrong) {

            System.out.println("Password successfully captured.");

        } else {

            System.out.println("Password is not correctly formatted; please ensure it has at least 8 characters, a capital letter, a number and a special character.");
        }

        // Phone number
        System.out.print("\nEnter cellphone number : ");
        String phonenumber = input.nextLine();

        boolean PhoneValid = false;

        if (phonenumber != null) {

            String numberPart = "";

            if (phonenumber.startsWith("+27")) {

                numberPart = phonenumber.substring(3);

            } else {

                numberPart = "";
            }

            boolean numberLength = numberPart.length() == 9;

            boolean isNumeric = true;

            try {

                Long.parseLong(numberPart);

            } catch (NumberFormatException e) {

                isNumeric = false;
            }

            PhoneValid = numberLength && isNumeric;
        }

        if (PhoneValid) {

            System.out.println("Cellphone number successfully added");

        } else {

            System.out.println("Cellphone number incorrectly formatted or missing international code");
        }

        if (isValid && isStrong && PhoneValid) {

            System.out.println("\nRegistration successful!");
            System.out.println("Welcome : " + name + " " + lastname);

        } else {

            System.out.println("\nRegistration failed. Please fix all errors");
        }

        // LOGIN
        boolean registered = true;

        if (registered) {

            System.out.println("\n=== LOGIN ===");

            System.out.print("\nEnter username : ");
            String loginUser = input.nextLine();

            System.out.print("Enter password : ");
            String loginPass = input.nextLine();

            boolean loginSuccess =
                    loginUser.equals(username) &&
                    loginPass.equals(password);

            if (loginSuccess) {

                System.out.println("Login successful. Welcome back " + name + " " + lastname);

                // QUICKCHAT 

                System.out.println("\nWelcome to QuickChat");

                System.out.print("How many messages do you want to send? ");
                int totalMessages = input.nextInt();
                input.nextLine();

                int sentMessages = 0;
                int choice;

                do {

                    // Menu
                    System.out.println("\n1. Send Message");
                    System.out.println("2. Show Messages");
                    System.out.println("3. Quit");
                    System.out.print("Choose option: ");

                    choice = input.nextInt();
                    input.nextLine();

                    switch (choice) {

                        case 1:

                            if (sentMessages < totalMessages) {

                                // Generate Message ID
                                Random rand = new Random();

                                long messageID =
                                        1000000000L +
                                        (long)(rand.nextDouble() * 9000000000L);

                                // Recipient
                                System.out.print("Enter recipient number: ");
                                String recipient = input.nextLine();

                                // Message
                                System.out.print("Enter message: ");
                                String message = input.nextLine();

                                // Validate message length
                                if (message.length() > 250) {

                                    System.out.println("Please enter a message of less than 250 characters.");

                                } else {

                                    // Create Message Hash
                                    String[] words = message.split(" ");

                                    String firstWord = words[0];
                                    String lastWord = words[words.length - 1];

                                    String hash =
                                            String.valueOf(messageID).substring(0, 2)
                                                    + ":" + (sentMessages + 1)
                                                    + ":" + firstWord + lastWord;

                                    hash = hash.toUpperCase();

                                    // Message options
                                    System.out.println("\n1. Send Message");
                                    System.out.println("2. Disregard Message");
                                    System.out.println("3. Store Message");
                                    System.out.print("Choose option: ");

                                    int option = input.nextInt();
                                    input.nextLine();

                                    if (option == 1) {

                                        sentMessages++;

                                        System.out.println("Message successfully sent");

                                        // Display message details
                                        System.out.println("\nMessage ID: " + messageID);
                                        System.out.println("Message Hash: " + hash);
                                        System.out.println("Recipient: " + recipient);
                                        System.out.println("Message: " + message);

                                    } else if (option == 2) {

                                        System.out.println("Press 0 to delete message");

                                        int delete = input.nextInt();
                                        input.nextLine();

                                        if (delete == 0) {

                                            System.out.println("Message deleted");
                                        }

                                    } else if (option == 3) {

                                        try {

                                            FileWriter file =
                                                    new FileWriter("messages.json", true);

                                            file.write("{\n");
                                            file.write("\"MessageID\":\"" + messageID + "\",\n");
                                            file.write("\"Hash\":\"" + hash + "\",\n");
                                            file.write("\"Recipient\":\"" + recipient + "\",\n");
                                            file.write("\"Message\":\"" + message + "\"\n");
                                            file.write("}\n");

                                            file.close();

                                            System.out.println("Message successfully stored");

                                        } catch (IOException e) {

                                            System.out.println("Error saving message");
                                        }
                                    }
                                }

                            } else {

                                System.out.println("Message limit reached");
                            }

                            break;

                        case 2:

                            System.out.println("Coming Soon.");
                            break;

                        case 3:

                            System.out.println("Total messages sent: " + sentMessages);
                            System.out.println("Goodbye!");
                            break;

                        default:

                            System.out.println("Invalid option");
                    }

                } while (choice != 3);

            } else {

                System.out.println("Login failed.Incorrect details");
            }
        }

        input.close();
    }
}

    