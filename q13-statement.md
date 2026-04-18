## Challenge Name
Hackathon Project Selection

## Description
You have 24 hours at a hackathon. Each project has a time requirement and a
coolness score. Find the maximum coolness score you can achieve without
exceeding your time limit.

## Problem Statement
Find the maximum coolness score you can achieve without
exceeding your time limit.

## Input Format
Line 1: Two integers N (number of projects) and T (total hours available)
Next N lines: Each contains "ProjectName time coolness"

### Example Inputs
Example 1:
```text
5 6
P1 6 16
P2 4 20
P3 6 15
P4 2 6
P5 6 26
```
Example 2:
```text
4 17
P1 8 27
P2 2 29
P3 7 13
P4 5 15
```
Example 3:
```text
4 16
P1 2 3
P2 7 38
P3 3 11
P4 4 6
```

## Constraints
- Difficulty: Medium
- Use an algorithm appropriate for competitive programming constraints.
- Prefer iterative and standard-library-only solutions for HackerRank compatibility.

## Output Format
Print the required result exactly as specified by the challenge.

### Example Outputs
Example 1:
```text
26 P2 P4
```
Example 2:
```text
71 P1 P2 P4
```
Example 3:
```text
58 P1 P2 P3 P4
```

## Tags
dynamic-programming, knapsack, medium
