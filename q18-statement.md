## Challenge Name
Ski Course Challenge

## Description
A competitive ski racer is designing a ski course that consists of N segments.
In each segment, there are M slopes available to choose from, arranged from left to right.
Each slope has an associated thrill value, which may be positive or negative.
The racer must choose exactly one slope per segment to form a complete ski course.

To ensure a smooth transition between slopes, the racer must follow one rule:
If the racer chooses a slope in column j in one segment, then in the next segment they
must choose a slope in column j or any column to its right (i.e., with index >= j).

Given the thrill values for each slope in every segment, determine the maximum total thrill
value the racer can achieve.

## Problem Statement
Given the thrill values for each slope in every segment, determine the maximum total thrill
value the racer can achieve.

## Input Format
- The first line contains two integers N and M (1 <= N, M <= 100), representing the number
  of segments and the number of slopes in each segment, respectively.
- The following N lines each contain M integers, where the j-th integer on the i-th line represents
  the thrill value of the slope in segment i and column j. (Each thrill value is between -1000 and 1000.)

### Example Inputs
Example 1:
```text
4 2
-8 0
13 8
8 20
-2 -8
```
Example 2:
```text
5 1
20
13
11
3
9
```
Example 3:
```text
6 3
18 8 17
-9 -6 13
11 -2 9
20 -8 6
-7 12 18
-1 14 2
```

## Constraints
- Difficulty: Medium
- Use an algorithm appropriate for competitive programming constraints.
- Prefer iterative and standard-library-only solutions for HackerRank compatibility.

## Output Format
Output a single integer: the maximum total thrill value achievable by selecting one slope per segment under the given rule.

### Example Outputs
Example 1:
```text
20
```
Example 2:
```text
56
```
Example 3:
```text
66
```

## Tags
dynamic-programming, optimization, medium
