# Python - Hello, World

This project is the first step into the world of Python! It covers the basics of the language, including script execution, environment variables, and fundamental operations like printing, string manipulation, and arithmetic.

## Technologies
* **Language:** Python 3.4.3
* **OS:** Ubuntu 20.04 LTS
* **Style:** `pycodestyle` (version 2.8.*)

## Requirements

### General
* Allowed editors: `vi`, `vim`, `emacs`.
* All your files will be interpreted/compiled on Ubuntu 20.04 LTS using `python3` (version 3.4.3).
* All your files should end with a new line.
* The first line of all your files should be exactly `#!/usr/bin/python3`.
* Your code should use the `pycodestyle` style (version 2.8.*).
* All your files must be executable.

### Shell Scripts
* The length of your scripts will be tested using `wc`.
* All your files should be exactly two lines long.

---

## Tasks

| Task Number | File | Description |
| :--- | :--- | :--- |
| **0. Run Python file** | [0-run](./0-run) | Shell script that runs a Python script stored in the environment variable `$PYFILE`. |
| **1. Run inline** | [1-run_inline](./1-run_inline) | Shell script that runs Python code stored in the environment variable `$PYCODE`. |
| **2. Hello, print** | [2-print.py](./2-print.py) | Python script that prints exactly `"Programming is like building a multilingual puzzle`, followed by a new line. |
| **3. Print integer** | [3-print_number.py](./3-print_number.py) | Prints an integer stored in a variable using f-strings (casting to string is not allowed). |
| **4. Print float** | [4-print_float.py](./4-print_float.py) | Prints a float with a precision of 2 digits using f-strings. |
| **5. Print string** | [5-print_string.py](./5-print_string.py) | Prints a string 3 times followed by its first 9 characters (no loops allowed). |
| **6. Play with strings** | [6-concat.py](./6-concat.py) | Concatenates two strings to print `Welcome to Holberton School!`. |
| **7. Copy - Cut - Paste** | [7-edges.py](./7-edges.py) | Demonstrates string slicing to extract specific parts of a word. |
| **8. Create a new sentence** | [8-concat_edges.py](./8-concat_edges.py) | Constructs a sentence using string slicing and joining without using string literals. |
| **9. Easter Egg** | [9-easter_egg.py](./9-easter_egg.py) | A Python script that prints "The Zen of Python", by Tim Peters (maximum 98 characters long). |

---

## Usage
To run any of the Python scripts, ensure they have executable permissions:
```bash
chmod +x <filename>.py
./<filename>.py
