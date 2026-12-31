# Use Regular Expressions to Find Patterns

Practice activity from the Google Cybersecurity Certificate (Automate Cybersecurity Tasks with Python), 2026-12-11

## Situation

This lab had two parts. The first was to extract device IDs that start with "r15", which marks an operating system that needs an update. The second was to extract IP addresses from a login log that also contained some invalid ones, then compare them against a list of flagged addresses.

## Task

Write regex patterns with Python's `re` module, pull out the matching device IDs and IP addresses, and loop through the addresses to flag the suspicious ones.

## Action

- Tasks 1-2: Imported `re` and printed the `devices` string to see the IDs I was looking for.
- Tasks 3-4: Built `r15\w+` (`\w` is an alphanumeric character, `+` is one or more) and ran `re.findall()`, which returned 4 device IDs.
- Task 5: Printed `log_file`. It holds usernames, dates, times and IPs, and some IPs are invalid (e.g. `1923.1689.3.24`).
- Tasks 6-7: A `\d\d\d` pattern per segment, joined by escaped periods (`\.`), missed addresses with shorter segments.
- Task 8: `\d+` caught the short ones but also returned invalid ones with more than three digits.
- Task 9: `\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}` returned 10 addresses, including the short-segment ones.
- Task 10: Created `flagged_addresses`, a list of four addresses previously flagged for unusual activity.
- Task 11: Looped through the addresses and used `if address in flagged_addresses` to print whether each needs further analysis.

## Result

The device search returned 4 IDs that need updating. The IP search returned 10 addresses, and 4 were flagged. I also saw that `{1,3}` still matched `192.168.103.106` out of the invalid `192.168.103.10654`, because there is no boundary check at the end. Adding `\b` would fix that.

## Key terms

- **`re.findall()`:** returns every match of a pattern
- **`\w` / `\d`:** alphanumeric character / digit
- **`+` / `{m,n}`:** one or more / between m and n repeats
- **`\.`:** a literal period
