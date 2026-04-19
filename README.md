// Imports

import java.util.ArrayList;
import java.util.Scanner;

public class gourmethaven {

    // Shared data (static so accessible from customer and admin)
    private static int[] food_prices;
    private static String[] food_names;
    private static int[] packageRegularPrices;
    private static int[] packageDiscountedPrices;
    private static String[] packageNames;
    private static String[] packageDescs;
    private static ArrayList<String> purchaseHistory = new ArrayList<>();


    // Ensures user enters a number from  1-3
    public static int getValidInt(Scanner scanner, String prompt, int min, int max, boolean allowZero) {
        int value;
        while (true) {
            System.out.print(prompt);
            String input = scanner.nextLine().trim();
            try {
                value = Integer.parseInt(input);
                if (allowZero && value == 0) return 0;
                if (value >= min && value <= max) return value;
                else System.out.println("Invalid input. Please enter a number between " + min + " and " + max + ".");
            } catch (NumberFormatException e) {
                System.out.println("Invalid input. Please enter a valid number (not text or symbols).");
            }
        }
    }

    // Used for quantities
    public static int getPositiveInt(Scanner scanner, String prompt, boolean allowZero) {
        int value;
        while (true) {
            System.out.print(prompt);
            String input = scanner.nextLine().trim();
            try {
                value = Integer.parseInt(input);
                if (allowZero && value == 0) return 0;
                if (value > 0) return value;
                else System.out.println("Quantity must be a positive number (1 or more).");
            } catch (NumberFormatException e) {
                System.out.println("Invalid input. Please enter a valid number.");
            }
        }
    }

    // Simplifies yes/no inputs
    public static boolean getValidYesNo(Scanner scanner, String prompt) {
        while (true) {
            System.out.print(prompt);
            String input = scanner.nextLine().trim().toLowerCase();
            if (input.equals("yes") || input.equals("y")) return true;
            else if (input.equals("no") || input.equals("n")) return false;
            else System.out.println("Invalid input. Please enter 'yes'/'y' or 'no'/'n'.");
        }
    }

    // Method to recalculate regular package prices based on current food prices
    private static void updatePackageRegularPrices() {
        // Family Fiesta Bundle: 2x Chicken Adobo + 1x Lechon Kawali + 2x Fried Rice + 1x Mixed Veggies
        packageRegularPrices[0] = 2 * food_prices[0] + food_prices[1] + 2 * food_prices[2] + food_prices[3];
        // Kawali Rice Combo: 1x Lechon Kawali + 1x Fried Rice + 1x Fruit Salad
        packageRegularPrices[1] = food_prices[1] + food_prices[2] + food_prices[4];
        // Vegetarian Delight: 2x Mixed Vegetables + 1x Fruit Salad + 1x Fried Rice
        packageRegularPrices[2] = 2 * food_prices[3] + food_prices[4] + food_prices[2];
    }

    // Customer mode - ordering part yes
    private static void customerMode(Scanner scanner) {
        while (true) {
            System.out.println("\n--- Customer Menu ---");
            System.out.println("1. Order");
            System.out.println("2. Back to Main Menu");

            int choice = getValidInt(scanner, "Pick a choice (1-2): ", 1, 2, false);

            if (choice == 1) {
                // Order (same as before – includes individual items & packages)
                System.out.println("\n--- Place Your Order ---");
                System.out.println("Order type:");
                System.out.println("0. Cancel order");
                System.out.println("1. Individual food items");
                System.out.println("2. Package (combo meal)");
                

                int orderType = getValidInt(scanner, "Choose (0-2): ", 0, 2, true);
                if (orderType == 0) {
                    System.out.println("Order cancelled. Returning to customer menu.");
                    continue;
                }

                int orderTotal = 0;
                StringBuilder orderDetails = new StringBuilder();

                if (orderType == 1) {
                    // Individual items
                    System.out.println("\n--- Individual Items ---");
                    for (int i = 0; i < food_names.length; i++) {
                        System.out.println((i + 1) + ". " + food_names[i] + " - " + food_prices[i] + " Pesos");
                    }
                    while (true) {
                        int itemNum = getValidInt(scanner, "Enter item number to add (or 0 to finish): ", 1, food_names.length, true);
                        if (itemNum == 0) {
                            break;
                        }
                        int qty = getPositiveInt(scanner, "Enter quantity: ", false);
                        int cost = food_prices[itemNum - 1] * qty;
                        boolean confirmed = getValidYesNo(scanner, "Add " + qty + "x " + food_names[itemNum - 1] + " (" + cost + " Pesos)? (yes/no): ");
                        if (confirmed) {
                            orderTotal += cost;
                            orderDetails.append(qty).append("x ").append(food_names[itemNum - 1])
                                    .append(" - ").append(cost).append(" Pesos\n");
                            System.out.println("Added to your order.");
                        } else {
                            System.out.println("Item not added.");
                        }
                    }
                } else if (orderType == 2) {
                    // Packages
                    System.out.println("\n--- Available Packages ---");
                    for (int i = 0; i < packageNames.length; i++) {
                        System.out.println((i + 1) + ". " + packageNames[i]);
                        System.out.println("   " + packageDescs[i]);
                        System.out.println("   Price: " + packageDiscountedPrices[i] + " Pesos (regular " + packageRegularPrices[i] + " Pesos)");
                        System.out.println();
                    }
                    while (true) {
                        int pkgNum = getValidInt(scanner, "Enter package number to add (or 0 to finish): ", 1, packageNames.length, true);
                        if (pkgNum == 0) {
                            break;
                        }
                        int qty = getPositiveInt(scanner, "Enter quantity of this package: ", false);
                        int cost = packageDiscountedPrices[pkgNum - 1] * qty;
                        boolean confirmed = getValidYesNo(scanner, "Add " + qty + "x " + packageNames[pkgNum - 1] + " (" + cost + " Pesos)? (yes/no): ");
                        if (confirmed) {
                            orderTotal += cost;
                            orderDetails.append(qty).append("x ").append(packageNames[pkgNum - 1])
                                    .append(" - ").append(cost).append(" Pesos\n");
                            orderDetails.append("Contents: ").append(packageDescs[pkgNum - 1]).append("\n");
                            System.out.println("Package added to your order.");
                        } else {
                            System.out.println("Package not added.");
                        }
                    }
                }

                if (orderTotal > 0) {
                    System.out.println("\nYour current order total: " + orderTotal + " Pesos");
                    boolean buyConfirmed = getValidYesNo(scanner, "Do you want to BUY this order? (yes/no): ");
                    if (buyConfirmed) {
                        System.out.println("Thank you for your purchase!");
                        String historyEntry = "Order total: " + orderTotal + "\n" + orderDetails.toString();
                        purchaseHistory.add(historyEntry);
                    } else {
                        System.out.println("Order cancelled. No items were bought.");
                    }
                } else {
                    System.out.println("No items selected. Nothing to buy.");
                }

            } else if (choice == 2) {
                System.out.println("Returning to main menu...");
                break;
            }
        }
    }

    // Admin mode – login and management
    private static void adminMode(Scanner scanner) {
        // Login
        System.out.println("\n--- Admin Login ---");
        System.out.print("Username: ");
        String username = scanner.nextLine().trim();
        System.out.print("Password: ");
        String password = scanner.nextLine().trim();

        if (!username.equals("admin") || !password.equals("1234")) {
            System.out.println("Invalid credentials. Access denied.");
            return;
        }
        System.out.println("Login successful!\n");

        while (true) {
            System.out.println("\n--- Admin Menu ---");
            System.out.println("1. View Order History");
            System.out.println("2. View / Change Food & Package Prices");
            System.out.println("3. Logout");

            int choice = getValidInt(scanner, "Pick a choice (1-3): ", 1, 3, false);

            if (choice == 1) {
                // View order history (same ArrayList)
                System.out.println("\n--- All Purchase History ---");
                if (purchaseHistory.isEmpty()) {
                    System.out.println("No orders yet.");
                } else {
                    for (int i = 0; i < purchaseHistory.size(); i++) {
                        System.out.println("Order #" + (i + 1));
                        System.out.println(purchaseHistory.get(i));
                    }
                }
            } else if (choice == 2) {
                // View / change prices
                System.out.println("\n--- Current Prices ---");
                System.out.println("Individual Food Items:");
                for (int i = 0; i < food_names.length; i++) {
                    System.out.println((i + 1) + ". " + food_names[i] + " : " + food_prices[i] + " Pesos");
                }
                System.out.println("\nPackage Items (Discounted Selling Price):");
                for (int i = 0; i < packageNames.length; i++) {
                    System.out.println((i + 1) + ". " + packageNames[i] + " : " + packageDiscountedPrices[i] + " Pesos (regular " + packageRegularPrices[i] + " Pesos)");
                }

                System.out.println("\nWhat would you like to change?");
                System.out.println("1. Change an individual food price");
                System.out.println("2. Change a package discounted price");
                System.out.println("3. Back to admin menu");

                int subChoice = getValidInt(scanner, "Choose (1-3): ", 1, 3, false);
                if (subChoice == 1) {
                    // Change food price
                    int itemIndex = getValidInt(scanner, "Enter food item number (1-" + food_names.length + "): ", 1, food_names.length, false);
                    int newPrice = getPositiveInt(scanner, "Enter new price (in Pesos): ", false);
                    food_prices[itemIndex - 1] = newPrice;
                    updatePackageRegularPrices();  // recalculate regular package prices
                    System.out.println("Price updated successfully!");
                } else if (subChoice == 2) {
                    // Change package discounted price
                    int pkgIndex = getValidInt(scanner, "Enter package number (1-" + packageNames.length + "): ", 1, packageNames.length, false);
                    int newPrice = getPositiveInt(scanner, "Enter new discounted price (in Pesos): ", false);
                    packageDiscountedPrices[pkgIndex - 1] = newPrice;
                    System.out.println("Package price updated successfully!");
                } else {
                    // back
                }
            } else if (choice == 3) {
                System.out.println("Logging out...");
                break;
            }
        }
    }

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        // Initialize data (prices and package info)
        food_names = new String[]{"Chicken Adobo Platter", "Lechon Kawali", "Fried Rice Bilao", "Mixed Vegetables", "Fruit Salad Bowl"};
        food_prices = new int[]{499, 299, 149, 99, 119};  // updated as per your request

        packageNames = new String[]{"Family Fiesta Bundle", "Kawali Rice Combo", "Vegetarian Delight"};
        packageDescs = new String[]{
            "2x Chicken Adobo + 1x Lechon Kawali + 2x Fried Rice + 1x Mixed Veggies",
            "1x Lechon Kawali + 1x Fried Rice + 1x Fruit Salad",
            "2x Mixed Vegetables + 1x Fruit Salad + 1x Fried Rice"
        };
        packageRegularPrices = new int[3];
        packageDiscountedPrices = new int[]{1599, 499, 399};  // example discounted prices (adjust as needed)
        updatePackageRegularPrices(); // compute initial regular prices

        // Outer main menu
        while (true) {
            System.out.println("Welcome to Gourmet Haven!");
            System.out.println("1. Customer");
            System.out.println("2. Admin");
            System.out.println("3. Exit");
            System.out.print("Choose an option (1-3): ");
            int mainChoice;
            try {
                mainChoice = Integer.parseInt(scanner.nextLine().trim());
            } catch (NumberFormatException e) {
                System.out.println("Invalid input. Please enter 1, 2, or 3.");
                continue;
            }

            if (mainChoice == 1) {
                customerMode(scanner);
            } else if (mainChoice == 2) {
                adminMode(scanner);
            } else if (mainChoice == 3) {
                System.out.println("Thank you for using Gourmet Haven. Goodbye!");
                scanner.close();
                return;
            } else {
                System.out.println("Invalid choice. Please enter 1, 2, or 3.");
            }
        }
    }

}

