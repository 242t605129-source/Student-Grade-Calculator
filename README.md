# Student-Grade-Calculator
A beginner-friendly Java project that calculates student total marks, average and grade using user input, arithmetic operators and conditional statements.

import java.util.Scanner;

public class StudentGradeCalculator {
public static void main(String[] args) {

    Scanner sc = new Scanner(System.in);

    System.out.print("Enter student name: ");
    String name = sc.nextLine();

    System.out.print("Enter marks in Subject 1: ");
    int m1 = sc.nextInt();

    System.out.print("Enter marks in Subject 2: ");
    int m2 = sc.nextInt();

    System.out.print("Enter marks in Subject 3: ");
    int m3 = sc.nextInt();

    int total = m1 + m2 + m3;

    double percentage = total / 3.0;

    System.out.println("\n----- Student Result -----");

    System.out.println("Student Name: " + name);
    System.out.println("Total Marks: " + total);
    System.out.println("Percentage: " + percentage + "%");

    if (percentage >= 90) {
        System.out.println("Grade: A");
    }
    else if (percentage >= 75) {
        System.out.println("Grade: B");
    }
    else if (percentage >= 60) {
        System.out.println("Grade: C");
    }
    else if (percentage >= 40) {
        System.out.println("Grade: D");
    }
    else {
        System.out.println("Grade: Fail");
    }

    sc.close();
}

}

output:
Enter student name: Chaitra

Enter marks in Subject 1: 90

Enter marks in Subject 2: 85

Enter marks in Subject 3: 95

----- Student Result -----

Student Name: Chaitra

Total Marks: 270

Percentage: 90.0%

Grade: A
