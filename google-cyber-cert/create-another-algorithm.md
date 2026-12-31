# Create Another Algorithm

Practice activity from the Google Cybersecurity Certificate (Automate Cybersecurity Tasks with Python), 2026-12-15

## Situation

The lab gave me a text file, `allow_list.txt`, that held the IP addresses allowed to access restricted content. Some of those addresses should no longer have access, and I had to remove them with Python instead of editing the file by hand.

## Task

Write an algorithm that parses `allow_list.txt` and removes every address in `remove_list`, then wrap it in a reusable function and use it to update the file.

## Action

- Task 1: Assigned `import_file = "allow_list.txt"` and `remove_list` to a list of four IPs, then printed both.
- Task 2: Opened the file with `with open(import_file, "r") as file:`. `"r"` means read only.
- Task 3: Used `ip_addresses = file.read()` and printed it. It came back as one long string, one IP per line.
- Task 4: Used `ip_addresses = ip_addresses.split()` to turn the string into a list so I could loop through it.
- Task 5: Built `for element in ip_addresses:` and printed each element.
- Task 6: Inside the loop I added `if element in remove_list:` and then `ip_addresses.remove(element)`.
- Task 7: Used `" ".join(ip_addresses)` to turn the list back into a string, then opened the file with `"w"` and wrote it back with `file.write(ip_addresses)`. I first typed `import_file.write(...)`, which gave an AttributeError because `import_file` is just the file name string. It has to be `file.write(...)`, the file object from the `with` statement. That crash left the file empty, since `"w"` erases the file as soon as it opens.
- Task 8: Reopened the file with `"r"`, read it into text, and printed it to check the update worked.
- Task 9: Put all the steps into `def update_file(import_file, remove_list):`.
- Task 10: Called `update_file("allow_list.txt", ["192.168.25.60", "192.168.140.81", "192.168.203.198"])` and read the file again to verify. My first attempt passed `ip_addresses` as the file name and gave a FileNotFoundError. The arguments have to be the file name first and the removal list second. I also had to restore the emptied file before the check showed real data.

## Result

After the function ran, `192.168.25.60` and `192.168.203.198` were gone from `allow_list.txt`. `192.168.140.81` was not in the file, so nothing changed for it. The function works on any file and any list of addresses.

## Key terms

- **Algorithm:** a set of steps that solves a problem
- **Parsing:** reading a file and breaking it into usable pieces
- **`with` statement:** opens a file and closes it automatically
- **`open()` modes:** `"r"` reads, `"w"` writes and erases what was there
- **`.read()`:** returns the whole file as one string
- **`.split()`:** turns a string into a list
- **`.join()`:** turns a list back into a string
- **`in` operator:** checks whether a value is in a list
- **`.remove()`:** deletes an item from a list
- **Parameters and arguments:** the names in the `def` line versus the values you pass in the call
