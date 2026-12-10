# Day 4 — Rock Paper Scissors

A command-line Rock Paper Scissors game built during Angela Yu's
100 Days of Code Python course.

Choose 0 for Rock, 1 for Paper or 2 for Scissors. The computer makes
a random choice, and the game displays both choices as ASCII art
before announcing a win, loss or draw.

## What I learned

- Importing and using the `random` module.
- Generating a random integer with `random.randint(0, 2)`.
- Storing ASCII art strings in a list.
- Selecting list elements using zero-based indexing.
- Converting user input to an integer with `int()`.
- Combining comparisons with `and` and `or`.
- Using `if` and `elif` to handle game outcomes and invalid numbers.
- Accounting for the exceptions: Rock beats Scissors, even though its number is lower.

## Reflection

I found this final assignment challenging. I practised understanding
list indexing, writing conditions and putting them in the right order.
While working on the project, I received guidance on `elif` syntax,
list indexing and missing game outcomes.

The submitted code is preserved as my Day 4 learning milestone.

## How to run

From the repository root, run:

```bash
python3 day-004-rock-paper-scissors/main.py
```

Enter a whole number: 0, 1 or 2.

## Validation

All nine combinations of valid player and computer choices were
checked against the Rock Paper Scissors rules. The outcome logic
produced the correct win, loss or draw in each case.

## Current limitations

- Non-integer input, such as text, causes a `ValueError`.
- Numbers outside 0–2 are rejected, but the computer choice is still displayed before the invalid-number message.
- The game plays one round per run.

## Course

Based on the Day 4 project from Angela Yu's 100 Days of Code course.
