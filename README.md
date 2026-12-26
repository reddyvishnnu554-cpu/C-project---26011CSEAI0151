#include <stdio.h>
#include <string.h>
#include <ctype.h>

#define MAX_PRODUCTS 40
#define MAX_NAME_LEN 35

// Helper function for case-insensitive string comparison
int equalsIgnoreCase(const char *str1, const char *str2) {
    while (*str1 && *str2) {
        if (tolower((unsigned char)*str1) != tolower((unsigned char)*str2)) {
            return 0;
        }
        str1++;
        str2++;
    }
    return *str1 == *str2;
}

// Helper function to clear leftover newline characters from input buffer
void clearBuffer() {
    int c;
    while ((c = getchar()) != '\n' && c != EOF);
}

// 1. Add a new product
void addProduct(char prodNames[][MAX_NAME_LEN], float prodPrices[], int *count) {
    if (*count >= MAX_PRODUCTS) {
        printf("Inventory full! Cannot add more than %d products.\n", MAX_PRODUCTS);
        return;
    }

    char name[MAX_NAME_LEN];
    float price;

    printf("Enter product name: ");
    fgets(name, MAX_NAME_LEN, stdin);
    name[strcspn(name, "\n")] = '\0'; // Remove trailing newline

    printf("Enter product price: ");
    if (scanf("%f", &price) != 1 || price < 0) {
        printf("Invalid price! Negative or non-numeric values are rejected.\n");
        clearBuffer();
        return;
    }
    clearBuffer();

    strcpy(prodNames[*count], name);
    prodPrices[*count] = price;
    (*count)++;
    printf("Product added successfully!\n");
}

// 2. Display the full price list
void displayProducts(char prodNames[][MAX_NAME_LEN], float prodPrices[], int count) {
    if (count == 0) {
        printf("No products in the list.\n");
        return;
    }

    printf("\n--- Full Price List ---\n");
    for (int i = 0; i < count; i++) {
        printf("%d. %-35s : $%.2f\n", i + 1, prodNames[i], prodPrices[i]);
    }
}

// 3. Case-insensitive search and price update
void updatePrice(char prodNames[][MAX_NAME_LEN], float prodPrices[], int count) {
    if (count == 0) {
        printf("No products available to update.\n");
        return;
    }

    char searchName[MAX_NAME_LEN];
    printf("Enter product name to update: ");
    fgets(searchName, MAX_NAME_LEN, stdin);
    searchName[strcspn(searchName, "\n")] = '\0';

    int foundIndex = -1;
    for (int i = 0; i < count; i++) {
        if (equalsIgnoreCase(prodNames[i], searchName)) {
            foundIndex = i;
            break;
        }
    }

    if (foundIndex == -1) {
        printf("Product '%s' not found.\n", searchName);
        return;
    }

    float newPrice;
    printf("Current price of '%s' is $%.2f. Enter new price: ", prodNames[foundIndex], prodPrices[foundIndex]);
    if (scanf("%f", &newPrice) != 1 || newPrice < 0) {
        printf("Invalid price! Update cancelled.\n");
        clearBuffer();
        return;
    }
    clearBuffer();

    prodPrices[foundIndex] = newPrice;
    printf("Price updated successfully!\n");
}

// 4. Find and display highest and lowest priced items (handles ties)
void findMinMax(char prodNames[][MAX_NAME_LEN], float prodPrices[], int count) {
    if (count == 0) {
        printf("No products in the list.\n");
        return;
    }

    float maxPrice = prodPrices[0];
    float minPrice = prodPrices[0];

    // First pass: identify the exact max and min prices
    for (int i = 1; i < count; i++) {
        if (prodPrices[i] > maxPrice) {
            maxPrice = prodPrices[i];
        }
        if (prodPrices[i] < minPrice) {
            minPrice = prodPrices[i];
        }
    }

    // Second pass: display all items matching maxPrice (handles ties)
    printf("\nMost Expensive Item(s) ($%.2f):\n", maxPrice);
    for (int i = 0; i < count; i++) {
        if (prodPrices[i] == maxPrice) {
            printf(" - %s\n", prodNames[i]);
        }
    }

    // Third pass: display all items matching minPrice (handles ties)
    printf("\nCheapest Item(s) ($%.2f):\n", minPrice);
    for (int i = 0; i < count; i++) {
        if (prodPrices[i] == minPrice) {
            printf(" - %s\n", prodNames[i]);
        }
    }
}

int main() {
    char prodNames[MAX_PRODUCTS][MAX_NAME_LEN];
    float prodPrices[MAX_PRODUCTS];
    int count = 0;
    int choice;

    do {
        printf("\n=== Price Updater & Min/Max Finder ===\n");
        printf("1. Add Product\n");
        printf("2. Display Full Price List\n");
        printf("3. Update Product Price\n");
        printf("4. Find Most & Least Expensive Items\n");
        printf("5. Exit\n");
        printf("Enter your choice: ");

        if (scanf("%d", &choice) != 1) {
            printf("Invalid input! Please enter a number.\n");
            clearBuffer();
            continue;
        }
        clearBuffer();

        switch (choice) {
            case 1:
                addProduct(prodNames, prodPrices, &count);
                break;
            case 2:
                displayProducts(prodNames, prodPrices, count);
                break;
            case 3:
                updatePrice(prodNames, prodPrices, count);
                break;
            case 4:
                findMinMax(prodNames, prodPrices, count);
                break;
            case 5:
                printf("Exiting program.\n");
                break;
            default:
                printf("Invalid choice! Select 1-5.\n");
        }
    } while (choice != 5);

    return 0;
}
