# Algorithm for File Updates in Python

Practice portfolio activity from the Google Cybersecurity Certificate (Automate Cybersecurity Tasks with Python), 2026-12-15

## Project description

In this scenario I'm a security professional at a health care company, and I look after the file of IP addresses allowed to sign in to a restricted subnetwork that holds patient records. When an employee should no longer have access, their IP address has to be taken off that allow list. I wrote a Python algorithm that opens the allow list file, checks it against a remove list of IP addresses, and deletes any matches. It then saves the updated list back to the file, so access to patient information stays limited to the right people.

## Open the file that contains the allow list

```python
import_file = "allow_list.txt"
remove_list = ["192.168.97.225", "192.168.158.170", "192.168.201.40", "192.168.58.57"]

with open(import_file, "r") as file:
```

First I assigned the file name "allow_list.txt" to the `import_file` variable. Then I used a `with` statement and the `open()` function to open the file. `open()` takes two arguments: the file to open and the mode. I used `"r"` because I only need to read the file at this point. The `with` statement closes the file automatically when its indented block ends, which prevents resource problems. The `as file` part stores the open file in the variable `file` while I work with it.

## Read the file contents

```python
    ip_addresses = file.read()
```

Inside the `with` statement, I used the `.read()` method to convert the contents of the file into a single string. I stored that string in the `ip_addresses` variable so I can work with the IP addresses in Python.

## Convert the string into a list

```python
    ip_addresses = ip_addresses.split()
```

To remove individual IP addresses, they need to be in a list instead of one long string. The `.split()` method does this. Called with no argument, it splits the string at whitespace, including new lines, so each IP address becomes its own list element. I reassigned the result to `ip_addresses`.

## Iterate through the remove list

```python
for element in remove_list:
```

A `for` loop repeats the same check for every IP address on the remove list. The `for` keyword starts the loop, `element` is the loop variable that holds the current IP address on each pass, and `in remove_list` tells Python which list to go through.

## Remove IP addresses that are on the remove list

```python
    if element in ip_addresses:
        ip_addresses.remove(element)
```

Inside the loop, a conditional checks whether the current `element` is in the `ip_addresses` list. If it is, the `.remove()` method deletes it from the list. The check matters because `.remove()` raises an error when the item is not in the list. Using `.remove()` this way works because there are no duplicates in the `ip_addresses` list, so one call removes the IP address completely.

## Update the file with the revised list of IP addresses

```python
ip_addresses = "\n".join(ip_addresses)

with open(import_file, "w") as file:
    file.write(ip_addresses)
```

Once the unwanted IP addresses were removed, I converted the list back into a string with the `.join()` method. I applied it to the string `"\n"` so each IP address goes on its own line in the file. Then I used a second `with` statement and `open()` with the `"w"` mode, which overwrites the file. The `.write()` method saved the revised string to `allow_list.txt`, replacing the old contents.

## Summary

This algorithm updates a file of allowed IP addresses by removing the ones on a remove list. It uses a `with` statement and the `open()` function to access `allow_list.txt`, then the `.read()` method to load the contents as a string. The `.split()` method turns that string into a list. A `for` loop goes through each IP address on the remove list, and the `.remove()` method deletes any that appear in the allow list. Finally, `.join()` converts the list back into a string, and `.write()` saves it over the original file. Together, these steps keep access to restricted patient information limited to approved employees.
