# Assign Python Variables

Practice activity from the Google Cybersecurity Certificate (Automate Cybersecurity Tasks with Python), 2026-12-04

## Situation

I was playing a security analyst writing code to automate analysis of login attempts to a device that only approved users can access. Before any automation, I needed variables to track the device ID, the approved usernames, the max login attempts per user, the current attempts, and whether the user is logged in. Variables let an analyst store and reuse that kind of data, and the data type decides what you can do with it.

## Task

Assign values to variables in a Jupyter notebook, check each variable's data type with `type()`, and use a comparison to see whether a user is within their login limit.

## Action

- Task 1: Assigned the device ID (`device_id = "72e08x0"`) and printed it to confirm the value.
- Task 2: Stored `type(device_id)` in `device_id_type`. It is string data (`str`) because it is text in quotes.
- Task 3: Created `username_list` with the approved usernames. A list holds several values in one variable, in square brackets.
- Task 4: Checked its type: `list`.
- Task 5: The list was out of date because a new employee (lpope) got access, so I reassigned `username_list` with "lpope" added and printed it before and after. Reassigning replaces the old value.
- Task 6: Set `max_logins = 3`. A number with no quotes is an integer (`int`).
- Task 7: Set `login_attempts = 2`, also an integer.
- Task 8: Printed `login_attempts <= max_logins`, which returned `True`.
- Task 9: Tried other values. Higher than `max_logins` gave `False`, at or below it gave `True`.
- Task 10: Set `login_status = False`. `True` and `False` (capitalized, no quotes) are Boolean values.

## Result

I can assign variables and check their types. Strings, lists, integers, and Booleans each showed up in a realistic login-tracking scenario. Comparing `login_attempts` to `max_logins` is the same idea as flagging a user who exceeds a login limit.

## Key terms

- **Variable:** a name that stores a value so you can reuse it
- **Assignment (`=`):** sets the value of a variable
- **Data type:** the kind of value (string, list, integer, Boolean)
- **`type()`:** built-in function that returns a value's data type
- **`<=`:** less than or equal to, returns a Boolean
