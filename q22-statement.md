## Challenge Name
Roman Walnuts

## Description
Hu Tao was reincarnated in ancient Rome and decided to open a large-scale production plant for walnuts. She sells walnuts in bags that can fill at most 5, 10, 50 or 100 walnuts each. Surprisingly, her business venture was way too successful despite not knowing how to read roman numerals! 

Help Hu Tao pack her products by translating and classifying the orders she received into the amount and size of bags. To be cost-efficient, she wants to minimize the amount of bags she uses, while using the smallest bags when possible since they large ones are quite expensive to produce.

## Problem Statement
Help Hu Tao pack her products by translating and classifying the orders she received into the amount and size of bags.

## Input Format
The first line of the input is the amount of orders N she has received. The next N lines will contain an integer with "nux" (meaning nuts in latin), separated by a space.

Each order line is formatted as: `<ROMAN_NUMERAL> nux`.

### Example Inputs
Example 1:
```text
7
LIV nux
CXVII nux
CXXII nux
CXLIV nux
LXVI nux
XCV nux
XLI nux
```
Example 2:
```text
5
LX nux
XCV nux
CXXXV nux
CXLIX nux
XV nux
```
Example 3:
```text
1
CXVII nux
```

## Constraints
- Difficulty: Medium
- Use an algorithm appropriate for competitive programming constraints.
- Prefer iterative and standard-library-only solutions for HackerRank compatibility.

## Output Format
For each order, choose bag counts that:

1. Minimize total number of bags.
2. If multiple solutions use the same number of bags, prefer the one using more smaller bags.

Then output the **total number of bags across all orders** for each bag size in this exact order: 5, 10, 50, 100.

Each line follows the format `i bag of j walnuts`, where `i` is the total count of bags of size `j`.

### Example Outputs
Example 1:
```text
0 bag of 5 walnuts
0 bag of 10 walnuts
4 bag of 50 walnuts
6 bag of 100 walnuts
```
Example 2:
```text
0 bag of 5 walnuts
0 bag of 10 walnuts
3 bag of 50 walnuts
4 bag of 100 walnuts
```
Example 3:
```text
0 bag of 5 walnuts
0 bag of 10 walnuts
1 bag of 50 walnuts
1 bag of 100 walnuts
```

## Tags
greedy, parsing, math, medium
