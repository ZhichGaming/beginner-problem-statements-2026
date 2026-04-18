## Challenge Name
Workshop Attendance

## Description
You are attending a hackathon that offers N workshops throughout the day. Each workshop has a start time and end time. You can only attend one workshop at a time, and you cannot attend a workshop if it starts before the previous one has ended (no partial attendance allowed).
What is the maximum number of workshops you can attend?

## Problem Statement
You are attending a hackathon that offers N workshops throughout the day.

## Input Format
First line: integer N (number of workshops)
Next N lines: two integers S and E, the start and end time of each workshop
(times are given in 24 hour format as integers, e.g. 9 means 9:00am)

### Example Inputs
Example 1:
```text
8
20 21
5 9
0 2
2 5
11 13
4 11
17 24
12 18
```
Example 2:
```text
2
4 7
1 2
```
Example 3:
```text
3
0 6
6 12
11 14
```

## Constraints
- Difficulty: Easy
- Use an algorithm appropriate for competitive programming constraints.
- Prefer iterative and standard-library-only solutions for HackerRank compatibility.

## Output Format
One integer — the maximum number of workshops you can attend

### Example Outputs
Example 1:
```text
5
```
Example 2:
```text
2
```
Example 3:
```text
2
```

## Tags
greedy, intervals, easy
