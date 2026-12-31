# Develop an Algorithm (Python Login Check)

Practice activity from the Google Cybersecurity Certificate (Automate Cybersecurity Tasks with Python), 2026-12-10

## Situation

In this lab I was a security analyst responsible for connecting users to their assigned devices. The system needed to check whether a user was approved and whether they brought the right device.

## Task

Build a Python algorithm that manages the approved users and devices lists and automates the login check.

## Action

- Task 1: Used indexes to see that `approved_users` and `approved_devices` line up, so the user at one index owns the device at the same index.
- Task 2: Used `.append()` to add a new employee and their device to the end of each list.
- Task 3: Used `.remove()` to take out an employee who left, along with their device.
- Task 4: Wrote an `if/else` with `in` to check whether a username is approved.
- Task 5: Used `.index()` to find a user's position and stored it in `ind`.
- Task 6: Used `ind` to pull that user's device from `approved_devices`.
- Task 7: Combined two conditions with `and` to check that the user is approved and the device matches.
- Task 8: Added an `elif` for an approved user on the wrong device.
- Task 9: Put it together in a `login(username, device_id)` function with a nested conditional, then tested a correct device, a wrong device and an unapproved user.

## Result

I built a reusable login check that handles all three cases. I also fixed a NameError caused by typing a colon instead of a comma between the function's parameters. An approved username on the wrong device could be a sign of unauthorized access, so checking both matters.

## Key terms

- **Algorithm:** a set of steps used to solve a problem
- **List:** an ordered collection of items
- **`.append()` / `.remove()` / `.index()`:** add to the end, remove the first match, find a position
- **Nested conditional:** an `if` statement inside another
- **Parameter:** a variable a function accepts as input
