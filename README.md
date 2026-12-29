# grade calculator

A Python-based GPA calculator that computes weighted Grade Point Average (GPA) using a 5-point grading system.

## Features

- Supports grades from A to F.
- Uses a 5-point grading scale.
- Calculates GPA based on course units.
- Accepts multiple course entries.
- Allows users to restart course entry.
- Allows users to finish course entry early.
- Handles invalid inputs.

## Grading System

| Grade | Grade Point |
|---|---:|
| A | 5 |
| B | 4 |
| C | 3 |
| D | 2 |
| E | 1 |
| F | 0 |

## Requirements

- Python 3.x
- No third-party libraries required.

## How to Run

1. Clone or download this repository.
2. Open a terminal in the project directory.
3. Run:

```bash
python Grade_Calculator.py
```

## How to Use

1. Enter the number of courses.
2. Enter the course entry, grade and course unit when prompted.
3. Continue until all courses have been entered.
4. The program calculates and displays your total course units and GPA.

### Special Commands

- `s` — Restart course entry.
- `=` — Finish entering courses early.

## GPA Calculation

The program uses the weighted GPA formula:

**GPA = Total Grade Points / Total Course Units**

Where:

**Total Grade Points = Σ (Grade Point × Course Unit)**

## Screenshots

### Screenshot 1
![Grade Calculator](screenshots/grade-calculator.png)

### Screenshot 2
![Grade Calculator](screenshots/grade-calculator-1.png)

## Author

Onofan Prosper Ude
