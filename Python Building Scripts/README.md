# Python: Building Scripts

> TryHackMe Premium Room — Python Programming and Cybersecurity

## Overview

This room focuses on developing practical Python scripting skills for cybersecurity tasks.

It covers functions, error handling, file operations, external libraries, and package management. The room concludes with a practical project: building a Password Strength Checker.

## Learning Objectives

- Create reusable functions using `def`.
- Understand parameters, arguments, and return values.
- Handle exceptions using `try` and `except`.
- Read and write files using Python.
- Import built-in and external libraries.
- Install packages using `pip`.
- Build a complete Password Strength Checker.
- Apply Python programming concepts to cybersecurity automation.

## Tasks and Answers

### Task 1 — Introduction

No answer needed.

### Task 2 — Functions

1. `return`
2. `80`
3. `5`

### Task 3 — Error Handling

1. `ValueError`
2. `FileNotFoundError`
3. `ZeroDivisionError`

### Task 4 — Reading and Writing Files

1. `with`
2. `.strip()`
3. `58`

### Task 5 — Libraries and Pip

1. `pip`
2. `string`
3. `5`

### Task 6 — Putting It All Together: Password Strength Checker

1. `0`
2. `Strong`
3. `14`

### Task 7 — Conclusion

No answer needed.

## Key Concepts and Tools

| Concept / Tool | Description |
|---|---|
| Functions | Reusable blocks of code that perform specific tasks. |
| Parameters | Variables defined in a function declaration. |
| Arguments | Values passed to a function when it is called. |
| Return | Sends a result back from a function to its caller. |
| Scope | Determines where variables can be accessed. |
| Exception Handling | Manages errors without unexpectedly terminating a program. |
| try / except | Python structures used to catch and handle exceptions. |
| File Handling | Reading, writing, and manipulating files. |
| with | Context manager that handles resource cleanup automatically. |
| Libraries | Collections of reusable code and functionality. |
| pip | Python package installer. |
| Password Strength Checker | Program that evaluates password characteristics and estimates password strength. |

## Important Python Examples

### Defining Functions

```python
def greet(name):
    print(f"Hello, {name}!")

greet("Alice")
```

### Returning Values

```python
def check_length(password, min_length=8):
    return len(password) >= min_length

print(check_length("Tr0ub4dor"))
```

### Exception Handling

```python
try:
    number = int(input("Enter a number: "))
    print(10 / number)

except ValueError:
    print("Invalid number.")

except ZeroDivisionError:
    print("Cannot divide by zero.")
```

### Reading Files

```python
with open("passwords.txt", "r") as file:
    content = file.read()
    print(content)
```

### Writing Files

```python
with open("report.txt", "w") as file:
    file.write("Security assessment completed.")
```

### Importing Libraries

```python
import string

characters = string.ascii_letters + string.digits

print(characters)
```

### Installing Packages

```bash
pip install package_name
```

## Cybersecurity Applications

Python scripting is widely used in cybersecurity for:

- Automating repetitive security tasks.
- Analyzing passwords and identifying weak credentials.
- Processing log files.
- Generating security reports.
- Automating reconnaissance.
- Building custom penetration testing tools.
- Managing and analyzing large datasets.

## Disclaimer

This write-up was created for educational purposes as part of the TryHackMe training platform.

All scripts and security testing activities should only be used in authorized environments.

## Room Link

[TryHackMe — Python: Building Scripts](https://tryhackme.com/)
