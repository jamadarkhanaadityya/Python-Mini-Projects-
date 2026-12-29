
#include <stdio.h>
#include <string.h>

#define MAX 50

struct Ticket {
    int ticketNo;
    char name[50];
    int age;
    char destination[50];
    int booked;
};

struct Ticket tickets[MAX];

int main() {
    int choice, i, ticketNo;
    int ticketCount = 0;

    for (i = 0; i < MAX; i++) {
        tickets[i].booked = 0;
    }

    while (1) {
        printf("\n===== TICKET RESERVATION SYSTEM =====\n");
        printf("1. Book Ticket\n");
        printf("2. View Ticket\n");
        printf("3. Cancel Ticket\n");
        printf("4. Available Seats\n");
        printf("5. Exit\n");

        printf("\nEnter your choice: ");
        scanf("%d", &choice);

        switch (choice) {

        case 1:
            if (ticketCount == MAX) {
                printf("All seats are booked!\n");
                break;
            }

            for (i = 0; i < MAX; i++) {
                if (tickets[i].booked == 0)
                    break;
            }

            tickets[i].ticketNo = i + 1;

            printf("Enter passenger name: ");
            scanf(" %[^\n]", tickets[i].name);

            printf("Enter age: ");
            scanf("%d", &tickets[i].age);

            printf("Enter destination: ");
            scanf(" %[^\n]", tickets[i].destination);

            tickets[i].booked = 1;
            ticketCount++;

            printf("\nTicket booked successfully!\n");
            printf("Your Ticket Number is: %d\n",
                   tickets[i].ticketNo);
            break;

        case 2:
            printf("Enter Ticket Number: ");
            scanf("%d", &ticketNo);

            if (ticketNo < 1 || ticketNo > MAX ||
                tickets[ticketNo - 1].booked == 0) {
                printf("Ticket not found!\n");
            } else {
                i = ticketNo - 1;

                printf("\n--- TICKET DETAILS ---\n");
                printf("Ticket Number: %d\n",
                       tickets[i].ticketNo);
                printf("Passenger Name: %s\n",
                       tickets[i].name);
                printf("Age: %d\n", tickets[i].age);
                printf("Destination: %s\n",
                       tickets[i].destination);
            }
            break;

        case 3:
            printf("Enter Ticket Number to Cancel: ");
            scanf("%d", &ticketNo);

            if (ticketNo < 1 || ticketNo > MAX ||
                tickets[ticketNo - 1].booked == 0) {
                printf("Ticket not found!\n");
            } else {
                tickets[ticketNo - 1].booked = 0;
                ticketCount--;
                printf("Ticket cancelled successfully!\n");
            }
            break;

        case 4:
            printf("Available Seats: %d\n",
                   MAX - ticketCount);
            break;

        case 5:
            printf("Thank you for using the system!\n");
            return 0;

        default:
            printf("Invalid choice! Try again.\n");
        }
    }

    return 0;
}
