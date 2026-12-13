# Number to Text Converter

## Links
- Presentation: https://docs.google.com/presentation/d/1dJtBRa2pOOelDe29uKjIAl20UTSXYw1b8zpPwphqSWI/edit?usp=sharing
- Video Walkthrough (20 min): [Insert 20-minute video link]

## Overview
A Java program that reads numbers from text files (`all_tests.txt` or `input.txt`), converts them into English words, and writes the results to output files (`all_output.txt` or `output.txt`).

- **Key Features:** Converts zero, negative numbers (`minus ...`), teen numbers (`10–19`), hyphenated tens (`forty-two`), hundreds, thousands, millions, and returns `Invalid input` for non-numeric or invalid text.
- **Challenges:** Handling zero as a special case, negative signs, irregular teen words, hyphenation between tens and units, and non-numeric inputs without crashing.
- **Possible Improvements:** Extend support to billions and larger scale numbers, add support for additional languages, and add automated expected-vs-actual test assertions.

## Algorithms & Data Structures
- **Place-Value Decomposition:** Uses integer division (`/`) and remainder/modulo (`%`) to split numbers into millions, thousands, hundreds, tens, teens, and units.
- **Modular Structure:** Organized into focused helper methods (`runAllTests`, `convertToWords`, `convertPositive`, `belowHundred`, `hundreds`, `thousands`, `millions`, `unit`, `teen`, `tens`) inside `Main.java`.
- **File I/O:** Uses `Scanner` to read input lines and `PrintWriter` / `FileWriter` to save results to text files.

## Project Structure
- `src/Main.java` — main program and helper methods
- `all_tests.txt` — batch test inputs (one test case per line)
- `all_output.txt` — generated batch test outputs
- `input.txt` / `output.txt` — single-input and single-output files
- `README.md` — project documentation

## Screenshots
Add screens
