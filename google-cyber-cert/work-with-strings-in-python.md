# Work with Strings in Python

Practice activity from the Google Cybersecurity Certificate (Automate Cybersecurity Tasks with Python), 2026-12-09

## Situation

In this lab I had to update an employee ID, pull characters from a device ID and break a URL into its parts.

## Task

Use Python string functions, concatenation, indexing and slicing to do this.

## Action

- Task 1: Converted the employee ID 4186 from an integer to a string with `str()`, checking the type before and after with `type()`.
- Task 2: Used `len()` and an `if` statement to flag an ID shorter than five characters.
- Task 3: Added "E" to the front of the short ID, making `E4186`.
- Task 4: Got the fourth character of device ID `r262c36` with `device_id[3]`.
- Task 5: Sliced the first three characters with `device_id[0:3]`.
- Task 6: Pulled `https://` from the URL with `url[0:8]`.
- Task 7: Used `url.index(".com")` to find where `.com` starts (19).
- Task 8: Stored that position in a variable called `ind`.
- Task 9: Pulled `.com` with `url[ind:ind+4]`.
- Task 10: Pulled the website name with `url[8:ind]`.

## Result

I standardized the employee ID and extracted the parts I needed from the device ID and URL.

## Key terms

- **String:** text data, written in quotes
- **Concatenation:** joining strings with `+`
- **Index:** a character's position, starting at 0
- **Slice:** part of a string, `[start:end]`, with the end excluded
- **`.index()`:** returns the position where a match first starts
