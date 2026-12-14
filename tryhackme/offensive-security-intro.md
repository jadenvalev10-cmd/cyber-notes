# Offensive Security Intro

TryHackMe

## Situation

My first hands-on room, covering what offensive security is and how rooms are structured.

## Task

Find hidden pages on a mock bank site and see what weak access control allows.

## Action

- Ran `dirb <URL>`, which brute-forces hidden directories and files on a target site against a wordlist.
- It turned up two hidden URLs, one of which led to an admin login.
- Got in and changed a mock bank account balance.

## Result

A good first look at how an unlinked admin panel with no real access control becomes a wide-open door.
