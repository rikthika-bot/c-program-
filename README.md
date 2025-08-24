#include <stdio.h>

int main() {
    int choice;
    int chocolate = 10, shake = 8, chips = 12, juice = 5, edrink = 7;

    printf("\n--- TCE Snacks Dispenser ---\n");
    printf("1. Chocolate     - ₹20 [%d left]\n", chocolate);
    printf("2. Milkshake     - ₹25 [%d left]\n", shake);
    printf("3. Chips         - ₹20 [%d left]\n", chips);
    printf("4. Juice         - ₹30 [%d left]\n", juice);
    printf("5. Energy Drink  - ₹35 [%d left]\n", edrink);
    printf("Choose an item number (1-5): ");
    scanf("%d", &choice);

    if (choice == 1) {
        if (chocolate > 0) {
            --chocolate;
            printf("\n--- BILL ---\nItem: Chocolate\nPrice: ₹20\nStock Remaining: %d\nEnjoy your snack!\n", chocolate);
        } else {
            printf("Sorry, Chocolate is out of stock.\n");
        }
    } else if (choice == 2) {
        if (shake > 0) {
            --shake;
            printf("\n--- BILL ---\nItem: Milkshake\nPrice: ₹25\nStock Remaining: %d\nEnjoy your drink!\n", shake);
        } else {
            printf("Sorry, Milkshake is out of stock.\n");
        }
    } else if (choice == 3) {
        if (chips > 0) {
            --chips;
            printf("\n--- BILL ---\nItem: Chips\nPrice: ₹20\nStock Remaining: %d\nEnjoy your snack!\n", chips);
        } else {
            printf("Sorry, Chips are out of stock.\n");
        }
    } else if (choice == 4) {
        if (juice > 0) {
            --juice;
            printf("\n--- BILL ---\nItem: Juice\nPrice: ₹30\nStock Remaining: %d\nEnjoy your drink!\n", juice);
        } else {
            printf("Sorry, Juice is out of stock.\n");
        }
    } else if (choice == 5) {
        if (edrink > 0) {
            --edrink;
            printf("\n--- BILL ---\nItem: Energy Drink\nPrice: ₹35\nStock Remaining: %d\nEnjoy your drink!\n", edrink);
        } else {
            printf("Sorry, Energy Drink is out of stock.\n");
        }
    } else {
        printf("Invalid choice. Please select a valid item.\n");
    }

    return 0;
}
