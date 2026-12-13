# Day 5 — Password Generator and FizzBuzz

## What I learned

- In [FizzBuzz](fizzbuzz.py), one loop visits each number from 1 to 100. Testing both divisors first ensures that 15 prints only FizzBuzz.
- In the [Password Generator](solution.py), three loops collect letters, symbols and digits in one list. Each call to `append()` adds a single character.
- `random.shuffle()` rearranges the list in place. The final loop reads the characters directly and builds a string with `+=`.

## Reflection

I completed FizzBuzz with guidance. I initially confused the step in
`range()` with the remainder from `%`. Tracing what happens at 15 helped
me understand why the order of conditions matters.

For the generator, I worked through Angela Yu's Day 5 course solution.
This study version uses shorter list declarations and omits the intermediate
prints. My next exercise is to rebuild it from a blank file and explain
why the list is created before the loops.

## How to run

From the repository root:

```bash
python3 day-005-password-generator/fizzbuzz.py
python3 day-005-password-generator/solution.py
```

Enter non-negative whole numbers for letters, symbols and digits.
For example, 4, 2 and 2 should produce eight characters.

## Validation and limitations

All 100 FizzBuzz outputs were checked. The generator was tested five times
per input combination for length and character counts: (4,2,2), (0,0,0),
(0,1,0), (5,0,0), (0,0,3) and (20,10,5).

The generator does not validate inputs. Negative counts produce no
characters for that category. Non-integer input raises a ValueError.
This exercise uses `random` and is unsuitable for real passwords.
