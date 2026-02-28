## 📌 Overview

This repository contains a clean and optimized C solution for **LeetCode Problem 13: Roman to Integer**.

The solution efficiently converts a valid Roman numeral (range: 1 to 3999) into its corresponding integer value using a right-to-left traversal strategy.

---

## 🧠 Problem Summary

Roman numerals are represented by seven symbols:

| Symbol | Value |
|--------|--------|
| I      | 1      |
| V      | 5      |
| X      | 10     |
| L      | 50     |
| C      | 100    |
| D      | 500    |
| M      | 1000   |

Normally, Roman numerals are written from largest to smallest (left to right).  
However, subtraction is used in the following cases:

- I before V or X → 4, 9  
- X before L or C → 40, 90  
- C before D or M → 400, 900  

---

## 🚀 Approach

This implementation uses a **Right-to-Left Traversal** method:

1. Traverse the string from right to left.
2. Keep track of the previous numeral value.
3. If the current value is less than the previous value → subtract it.
4. Otherwise → add it.

This approach naturally handles all subtraction cases without explicitly checking symbol pairs.

---



## ⏱ Time Complexity

**O(n)**  
We traverse the string once.

---

## 📦 Space Complexity

**O(1)**  
We use a fixed-size array for character-to-value mapping.

---

## 🧪 Example

Input:
```
"MCMXCIV"
```

Output:
```
1994
```

Explanation:
- M = 1000  
- CM = 900  
- XC = 90  
- IV = 4  

Total = 1994

---

## 🎯 Key Highlights

- Clean and interview-ready implementation
- Handles all subtraction cases efficiently
- Optimized for LeetCode constraints
- No extra memory allocations
