# Day 2 — Tip Calculator

A small Python program that calculates how much each person should pay
when splitting a bill, including a percentage tip.

## What I learned

- Converting user input to numbers with `float()` and `int()`.
- Calculating percentages using division by 100.
- Using arithmetic operators to calculate and split a total.
- Storing intermediate results in variables.
- Rounding a result with `round()`.
- Displaying variables in text using f-strings.

## Reflection

I completed this project with step-by-step guidance.
I initially struggled to connect user input to variables and use those
values in a calculation. Breaking the problem into the tip amount,
total bill and amount per person helped me follow the calculation.

## How to run

From the repository root, run:

```bash
python day-002-tip-calculator/main.py
```

Enter the bill using a dot for decimals, a whole-number tip percentage,
and a positive whole number of people.

For example, a $100 bill with a 12% tip split between 4 people
results in $28 per person.

## Current limitations

The program assumes valid input and does not yet handle text instead
of numbers or zero people. `round(..., 2)` rounds the value but does
not always display two decimal places.

## Course

Based on the Day 2 project from Angela Yu's 100 Days of Code course.
