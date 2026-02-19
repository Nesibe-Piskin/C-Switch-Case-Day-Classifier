# C-Switch-Case-Day-Classifier
A C program that classifies days of the week as weekdays or weekends using efficient switch-case logic.
This repository contains a C program designed to demonstrate the use of conditional logic through the `switch-case` statement.

## Overview
The program takes an integer input from the user (1-7) representing the days of the week and categorizes them into **"Weekday"** or **"Weekend"**. It is a practical example of handling multiple cases with shared outputs.

## Key Concepts Demonstrated
* **Switch-Case Fall-through:** Using multiple `case` labels for a single block of code (e.g., cases 1 through 5 all trigger the "Weekday" output).
* **User Input Handling:** Utilizing `scanf` to capture integer data.
* **Default Case:** Implementing a `default` statement to handle invalid inputs outside the 1-7 range.
* **Flow Control:** Using `break` statements to prevent unintended execution of subsequent cases.

## Code Logic
* Input **1-5**: Returns "Weekday".
* Input **6-7**: Returns "Weekend".
* **Other**: Returns "Invalid number".

## How to Compile and Run
To test this program:

1.  **Compile:**
    ```bash
    gcc main.c -o day_classifier
    ```
2.  **Run:**
    ```bash
    ./day_classifier
    ```

---
*This project focuses on clean code structure and fundamental control flow in C.*
