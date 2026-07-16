# Personal Information Manager

## Project Description

This is my first Python project created as part of **Week 1: Python Basics**.

The **Personal Information Manager** is a simple Python application that stores and displays personal information using variables, user input, calculations, and formatted output. It also validates user input to ensure that required information is entered correctly.

---

## Project Objectives

- Learn the basics of Python programming.
- Understand variables and data types.
- Practice user input and output.
- Learn string formatting using f-strings.
- Implement basic input validation.
- Create a complete Python application.

---

## What I Learned

### Variables
- Learned how to store different types of data using variables.

### Input and Output
- Learned how to collect information using `input()`.
- Learned how to display information using `print()`.

### String Formatting
- Used **f-strings** to create clean and readable output.

### Input Validation
- Implemented **while loops** to prevent empty input.

### Calculations
- Calculated age in months using arithmetic operators.

---

## Features

- Stores personal information:
  - Name
  - Age
  - City
  - Hobby

- Accepts user input:
  - Favorite Food
  - Favorite Color

- Validates user input.

- Calculates age in months.

- Displays formatted output.

- Includes welcome and thank you messages.

---

## Technologies Used

- Python 3
- Visual Studio Code
- Git & GitHub

---

## Project Structure

```text
.
├── personal_info.py
├── README.md
├── test_inputs.txt
├── .gitignore
└── screenshots
    ├── output1.png
    └── output2.png
```

---

## How to Run This Program

### Prerequisites

- Python 3 installed on your computer.
- Visual Studio Code (optional).

### Steps

1. Open Terminal or Command Prompt.
2. Navigate to the project folder.

```bash
cd week1-personal-info
```

3. Run the program.

```bash
python personal_info.py
```

4. Enter your favorite food.
5. Enter your favorite color.
6. View the output.

---

## Technical Requirements Completed

- ✔ Used variables to store personal information.
- ✔ Collected user input.
- ✔ Used input validation with `while` loops.
- ✔ Used comments in the code.
- ✔ Used f-strings for formatted output.
- ✔ Calculated age in months.

---

## Sample Output

```text
========================================
WELCOME TO PERSONAL INFORMATION MANAGER
========================================

Please tell me about yourself:

What's your favorite food? PANIPURI
What's your favorite color? PINK

========================================
YOUR INFORMATION
========================================

Name: KHUSHI KUMARI
Age: 18 years (216 months old)
City: DELHI
Hobby: LEARNING PYTHON

Favorite Food: PANIPURI
Favorite Color: PINK

========================================
Thanks for using this program!
========================================
```

---

## Testing

### Test Case 1

**Input**

- Favorite Food: Panipuri
- Favorite Color: Pink

**Expected Result**

The program displays all personal information correctly.

---

### Test Case 2

**Input**

- Favorite Food: Pizza
- Favorite Color: Blue

**Expected Result**

The program displays all personal information correctly.

---

### Test Case 3

**Input**

- Favorite Food: *(Empty)*

**Expected Result**

The program asks the user to enter the favorite food again.

---

### Test Case 4

**Input**

- Favorite Color: *(Empty)*

**Expected Result**

The program asks the user to enter the favorite color again.

---

## Screenshots

### Program Execution

![Program Execution](screenshots/output1.png)

### Final Output

![Final Output](screenshots/output2.png)

---

## Challenges & Solutions

### Challenge

The user might enter empty input.

### Solution

Implemented input validation using `while` loops to repeatedly ask for input until a valid value is entered.

---

### Challenge

Formatting the output neatly.

### Solution

Used **f-strings**, headings, and separators to improve readability.

---

## Conclusion

This project helped me understand the fundamentals of Python programming, including variables, user input, calculations, formatted output, validation, and basic programming concepts. It provided a strong foundation for future Python projects.

---

## Author

**Khushi Kumari**

B.Tech CSE Student

Python Enthusiast
