## Challenge Name
Coffee Order Splitter

## Description
You and your friends just finished a brutal coding session at the hackathon and decide to order coffee from the campus café. The barista gives you one long string containing everyone's orders separated by commas, but the receipt printer is broken and prints everything without spaces. Write a program that takes the messy string and your friend's name, then returns how many times that friend ordered coffee.

## Problem Statement
Write a program that takes the messy string and your friend's name, then returns how many times that friend ordered coffee.

## Input Format
Line 1: A string containing coffee orders in the format "name:drink,name:drink,..." (no spaces)
Line 2: A friend's name to search for

### Example Inputs
Example 1:
```text
Bob:Latte,Chloe:Tea,Bob:Tea,Bob:Tea,Alice:Tea,Alice:Latte,Dan:Espresso,Chloe:Latte
Alice
```
Example 2:
```text
Alice:Latte,Alice:Latte
Bob
```
Example 3:
```text
Bob:Mocha,Alice:Latte,Bob:Latte
Chloe
```

## Constraints
- Difficulty: Easy
- Use an algorithm appropriate for competitive programming constraints.
- Prefer iterative and standard-library-only solutions for HackerRank compatibility.

## Output Format
Print the required result exactly as specified by the challenge. Example output line: 3

### Example Outputs
Example 1:
```text
2
```
Example 2:
```text
0
```
Example 3:
```text
0
```

## Tags
strings, parsing, easy
