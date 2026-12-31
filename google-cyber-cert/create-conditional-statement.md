# Create a Conditional Statement

Practice activity from the Google Cybersecurity Certificate (Automate Cybersecurity Tasks with Python)

## Situation

First I had to check whether a user's operating system needed an update. Then I had to investigate login attempts to a device: were they made by approved users, and did they happen during organization hours?

## Task

Use Python conditional statements (`if`, `elif`, `else`) and the `or`, `and`, and `in` operators to automate those checks and print the right message for each case.

## Action

- Task 1: Wrote a basic `if` statement. If `system == "OS 2"`, print "no update needed". OS 2 is the up-to-date system. OS 1 and OS 3 are not.
- Task 2: Changed `system` to "OS 1". It printed nothing, because the condition was False and there was no other branch.
- Task 3: Added an `else` branch that prints "update needed".
- Task 4: Replaced `else` with two `elif` statements for "OS 1" and "OS 3". Any other value (like "OS 4") prints nothing, which is more precise than a bare `else`.
- Task 5: Combined the two `elif` statements with `or`. Same behavior, fewer lines.
- Task 6: Stored two approved users in variables and compared `username` against both with `or`, printing whether the user has access to the device.
- Task 7: Put the approved users in `approved_list` and used `if username in approved_list`. This scales much better than one variable per user.
- Task 8: Used a Boolean, `organization_hours`, to report whether the login attempt was made during organization hours.
- Task 9: Ran the allow list check and the hours check together with different values. They run separately, so the output is two messages.
- Task 10: Joined both into one statement: `if username in approved_list and organization_hours == True`.

## Result

I can build conditional logic that makes a decision from one or more conditions. `and` means both must be true, `or` means either one is enough, and `in` checks whether a value is in a list. This kind of logic can automate access checks and login monitoring instead of reviewing each case by hand.

## Key terms

- **Conditional statement:** code that only runs when a condition is met
- **`if` / `elif` / `else`:** first condition, additional conditions in order, fallback
- **`==`:** checks whether two values are equal (a single `=` assigns)
- **`in`:** checks whether a value is in a sequence
- **Allow list:** approved users or items; anything not on it is denied
