# Make-Up-Store-Inventory-Description.

Make-Up Store Inventory System is a C program used to manage cosmetic products, stock quantities, prices, and product details. It helps store owners easily add, view, search, update, and delete product records and keeps track of available stock.
#include <stdio.h>
#include <string.h>

#define MAX 100

struct Product {
    int id;
    char name[50];
    int quantity;
    float price;
};

int main() {
    struct Product p[MAX];
    int count = 0, choice, id, i, found;

    while (1) {
        printf("\n===== MAKE-UP STORE INVENTORY =====\n");
        printf("1. Add Product\n");
        printf("2. View Products\n");
        printf("3. Search Product\n");
        printf("4. Update Product\n");
        printf("5. Delete Product\n");
        printf("6. Exit\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch (choice) {

        case 1:
            if (count >= MAX) {
                printf("Inventory is full!\n");
                break;
            }

            printf("Enter Product ID: ");
            scanf("%d", &p[count].id);

            printf("Enter Product Name: ");
            scanf(" %[^\n]", p[count].name);

            printf("Enter Quantity: ");
            scanf("%d", &p[count].quantity);

            printf("Enter Price: ");
            scanf("%f", &p[count].price);

            count++;
            printf("Product added successfully!\n");
            break;

        case 2:
            if (count == 0) {
                printf("No products available.\n");
            } else {
                printf("\nID\tProduct\t\tQuantity\tPrice\n");
                printf("---------------------------------------------\n");

                for (i = 0; i < count; i++) {
                    printf("%d\t%-15s\t%d\t\t%.2f\n",
                           p[i].id, p[i].name,
                           p[i].quantity, p[i].price);
                }
            }
            break;

        case 3:
            printf("Enter Product ID to search: ");
            scanf("%d", &id);

            found = 0;

            for (i = 0; i < count; i++) {
                if (p[i].id == id) {
                    printf("\nProduct Found!\n");
                    printf("ID       : %d\n", p[i].id);
                    printf("Name     : %s\n", p[i].name);
                    printf("Quantity : %d\n", p[i].quantity);
                    printf("Price    : %.2f\n", p[i].price);
                    found = 1;
                    break;
                }
            }

            if (!found)
                printf("Product not found.\n");
            break;

        case 4:
            printf("Enter Product ID to update: ");
            scanf("%d", &id);

            found = 0;

            for (i = 0; i < count; i++) {
                if (p[i].id == id) {
                    printf("Enter new quantity: ");
                    scanf("%d", &p[i].quantity);

                    printf("Enter new price: ");
                    scanf("%f", &p[i].price);

                    printf("Product updated successfully!\n");
                    found = 1;
                    break;
                }
            }

            if (!found)
                printf("Product not found.\n");
            break;

        case 5:
            printf("Enter Product ID to delete: ");
            scanf("%d", &id);

            found = 0;

            for (i = 0; i < count; i++) {
                if (p[i].id == id) {
                    for (int j = i; j < count - 1; j++) {
                        p[j] = p[j + 1];
                    }

                    count--;
                    printf("Product deleted successfully!\n");
                    found = 1;
                    break;
                }
            }

            if (!found)
                printf("Product not found.\n");
            break;

        case 6:
            printf("Thank you for using Make-Up Store Inventory System!\n");
            return 0;

        default:
            printf("Invalid choice! Please try again.\n");
        }
    }

    return 0;
}
