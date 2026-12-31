# Create More Functions

Practice activity from the Google Cybersecurity Certificate (Automate Cybersecurity Tasks with Python)

## Situation

The lab gave me a list of failed login attempts per month (Jan to Dec): 119, 101, 99, 91, 92, 105, 108, 85, 88, 90, 264, 223. I needed to spot patterns that could mean malicious activity. I also needed a function that compares a user's logins today to their average.

## Task

Use built-in Python functions to examine the list. Then build and expand a function called `analyze_logins()`, and use its return value in a conditional that raises an alert.

## Action

- Task 1: Printed `sorted(failed_login_list)` and noticed a big jump from 119 to 223.
- Task 2: Used `max()` to isolate the highest value, 264. It's the 11th item, so November is the month to investigate.
- Task 3: Defined `analyze_logins(username, current_day_logins)` to print the day's login total. Nothing displays until the function is called.
- Task 4: Called `analyze_logins("ejones", 9)`. It works for whatever username and count I pass in.
- Task 5: Added an `average_day_logins` parameter and printed the average.
- Task 6: Added `login_ratio = current_day_logins / average_day_logins`, which gave 3.0. The lab says to assume the average is never 0, because dividing by zero raises a ZeroDivisionError.
- Task 7: Added `return login_ratio` and stored the result in `login_analysis`.
- Task 8: If `login_analysis >= 3`, print "Alert! This account has more login activity than normal." It fired because the ratio was exactly 3.0.

## Result

I ended up with a reusable function that reports a user's logins today, their average, and the ratio between them, and returns the ratio so other code can act on it.

## Key terms

- **Built-in function:** ships with Python (`print`, `sorted`, `max`)
- **User-defined function:** a function I write with `def`
- **Parameter vs argument:** names in the `def` line vs values passed in
- **`return`:** keyword that sends a value back to the caller
