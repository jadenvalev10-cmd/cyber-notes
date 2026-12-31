# Import and Parse a Text File

Practice activity from the Google Cybersecurity Certificate (Automate Cybersecurity Tasks with Python), 2026-12-14

## Situation

In this lab I had to prepare a login log for analysis and record which IP addresses are allowed to access restricted information.

## Task

Open and read a security log, split it into a list, add a missing entry, and create a text file of allowed IP addresses.

## Action

- Task 1: Used a `with` statement and `open()` in `"r"` mode to open `login.txt`.
- Task 2: Used `.read()` to store the file's contents as a string in `text`.
- Task 3: Used `.split()` to turn the string into a list, with each log entry as its own element.
- Task 4: Opened the log in `"a"` mode and used `.write()` to add the missing entry. I read the file again and saw the new entry at the end.
- Task 5: Created `import_file` for `"allow_list.txt"` and looked at `ip_addresses`, a string of allowed IPs.
- Task 6: Opened `allow_list.txt` in `"w"` mode and wrote the IP addresses to it. Then I reopened it in `"r"` mode, read it into `text`, and printed it. My first try left off `as file` and the `()` on `.read`, so it printed the method instead of the contents. Adding both fixed it.

## Result

I imported, parsed and updated a security log, and created an allow list file that I checked by reading it back.

## Key terms

- **`with`:** closes the file automatically when the block ends
- **`open()`:** opens a file in a chosen mode
- **`"r"` / `"w"` / `"a"`:** read / write (overwrites) / append (adds to the end)
- **`.read()`:** returns the file's contents as a string
- **`.write()`:** writes a string to a file
- **`.split()`:** breaks a string into a list, on whitespace by default
