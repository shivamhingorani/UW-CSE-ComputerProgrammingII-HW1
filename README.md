# Assignment 1 — Letter Inventory

**Course:** CSE 143: Computer Programming II  
**Institution:** University of Washington  
**Language:** Java

---

## Overview

Implements a `LetterInventory` class that tracks the frequency of each letter (a–z) in a given string. The underlying data structure is a fixed-size integer array of length 26, with each index corresponding to a letter.

### Key Functionality

| Method | Description |
|---|---|
| `LetterInventory(String data)` | Constructs the inventory by counting letters (case-insensitive) |
| `get(char letter)` | Returns the count for a specific letter |
| `set(char letter, int value)` | Updates the count for a specific letter |
| `add(LetterInventory other)` | Returns a new inventory with element-wise summed counts |
| `subtract(LetterInventory other)` | Returns a new inventory with element-wise subtracted counts, or `null` if any result would be negative |
| `size()` | Returns the total number of letters tracked |
| `isEmpty()` | Returns true if all counts are zero |
| `toString()` | Returns a bracketed, sorted string of letters (e.g., `[aabcc]`) |

The `subtract` method enables downstream use by the Anagram Solver (Assignment 6), which checks whether one inventory can be "subtracted" from another to determine if a word is a valid anagram component.

---

## Repository Structure

```
(1) Letter Inventory/
├── README.md       ← you are here
└── src/            ← private submodule (source code + test suite + score report)
```

> **Academic integrity:** Source code is kept private to protect UW CSE 143 course materials. Contact me directly for access.
