## Challenge Name
Repository Merge Conflicts

## Description
You're managing a Git repository and need to detect merge conflicts. Given two branches with file modifications, determine which files will have conflicts. A conflict occurs when the same line number in the same file is modified in both branches.

## Problem Statement
Given two branches with file modifications, determine which files will have conflicts.

## Input Format
Line 1: An integer N (number of modifications in branch A)
Next N lines: Each contains "filename line_number" for branch A
Line N+2: An integer M (number of modifications in branch B)
Next M lines: Each contains "filename line_number" for branch B

### Example Inputs
Example 1:
```text
3
b.py 36
d.py 13
d.py 29
5
b.py 27
d.py 33
d.py 11
a.py 2
c.py 9
```
Example 2:
```text
1
d.py 38
3
d.py 21
b.py 35
b.py 3
```
Example 3:
```text
2
c.py 26
d.py 35
3
b.py 4
b.py 31
a.py 32
```

## Constraints
- Difficulty: Medium
- Use an algorithm appropriate for competitive programming constraints.
- Prefer iterative and standard-library-only solutions for HackerRank compatibility.

## Output Format
Print the required result exactly as specified by the challenge. Example output line: main.py

### Example Outputs
Example 1:
```text

```
Example 2:
```text

```
Example 3:
```text

```

## Tags
sets, simulation, medium
