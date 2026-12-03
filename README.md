# Capstone-project-using-C
Capstone project using C
Team Name: - Segmentation Fault
Poject: - Student Attendance Analyzer
Names of Team Members: -
Shubham Das (590033500) [B15]
Ayush Roy (590033311) [B15]
Taanish Agarwal (590034642) [B15]

The problem: -
Calculating attendance by hand for every student is slow, 
repetitive and easy to get wrong, especially when checking 
the 75% eligibility rule.

The objective: -
Build a C program that takes each student’s classes held 
and attended, works out the percentage, and clearly marks 
who is Eligible and who has a Shortage.

Pseudo Code: -
#include <stdio.h>

int main(void) {
    int n, i;
    char name[50][30];
    int attended[50], total[50];
    float percent[50], sum = 0;
    int defaulters = 0;

    printf("Enter number of students (max 50): ");
    scanf("%d", &n);

    for (i = 0; i < n; i++) {
        printf("\nStudent %d name: ", i + 1);
        scanf("%s", name[i]);
        printf("Total classes held: ");
        scanf("%d", &total[i]);
        printf("Classes attended: ");
        scanf("%d", &attended[i]);

        percent[i] = attended[i] * 100.0 / total[i];
        sum += percent[i];
    }

    printf("\n%-15s %-10s %-10s\n", "Name", "Percent", "Status");
    printf("----------------------------------\n");

    for (i = 0; i < n; i++) {
        printf("%-15s %-9.2f%% ", name[i], percent[i]);
        if (percent[i] >= 75)
            printf("Eligible\n");
        else {
            printf("Shortage\n");
            defaulters++;
        }
    }

    printf("\nAverage attendance: %.2f%%\n", sum / n);
    printf("Students below 75%%: %d\n", defaulters);

    return 0;
}
