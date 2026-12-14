# Create Loops

Google Cybersecurity Certificate activity (Automate Cybersecurity Tasks with Python)

## Situation

I was working as a security analyst writing Python to automate repetitive work: displaying connection failure messages, checking login attempt IPs against an allow list, and generating employee IDs for a Sales department.

## Task

Write loops that repeat an action a set number of times, loop through a list, stop when a condition is met, and generate a range of values.

## Action

- Task 1: Wrote a `for` loop with `range(3)` that printed "Connection could not be established." three times.
- Task 2: Stored the number of attempts in `connection_attempts` and passed it into `range()`, so changing the variable changes the loop without editing it.
- Task 3: Did the same job with a `while` loop and a counter that goes up each pass. Without that increment the loop never ends.
- Task 4: Looped over the `ip_addresses` list and printed each element.
- Task 5: Put an `if` statement inside the loop to print whether each IP is on the `allow_list`. Of the 6 IPs, 2 were allowed.
- Task 6: Added `break` in the `else` branch so the loop stops at the first IP that isn't allowed and calls for further investigation.
- Task 7: Generated employee IDs from 5000 to 5150 in steps of 5 with a `while` loop.
- Task 8: Added `if i == 5100` to print "Only 10 valid employee ids remaining". The `print(i)` comes first, so 5100 prints before the alert.

## Result

A `for` loop fits when I know how many times to repeat or I'm going through a list. A `while` loop fits when I'm repeating until a condition changes. `if/else` inside a loop lets me check each item, and `break` ends the loop early once something suspicious turns up.

## Key terms

- **`for` loop:** repeats over a sequence
- **`while` loop:** repeats while a condition is true
- **`range()`:** generates a sequence of numbers
- **`break`:** exits a loop early
