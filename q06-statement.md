## Challenge Name
Duplicate File Detector

## Description
You're cleaning up your laptop before the hackathon and notice you have multiple files with similar names. Write a program that takes a list of filenames and identifies which files are duplicates based on their content hash (represented as an integer). Return the groups of duplicate files.

## Problem Statement
Write a program that takes a list of filenames and identifies which files are duplicates based on their content hash (represented as an integer).

## Input Format
Line 1: An integer N (number of files)
Next N lines: Each contains "filename hash" separated by a space

### Example Inputs
Example 1:
```text
7
f0.txt 6
f1.txt 3
f2.txt 5
f3.txt 3
f4.txt 5
f5.txt 6
f6.txt 4
```
Example 2:
```text
10
f0.txt 3
f1.txt 5
f2.txt 3
f3.txt 5
f4.txt 4
f5.txt 1
f6.txt 1
f7.txt 2
f8.txt 4
f9.txt 1
```
Example 3:
```text
5
f0.txt 3
f1.txt 4
f2.txt 5
f3.txt 1
f4.txt 1
```

## Constraints
- Difficulty: Easy
- Use an algorithm appropriate for competitive programming constraints.
- Prefer iterative and standard-library-only solutions for HackerRank compatibility.

## Output Format
Print the required result exactly as specified by the challenge. Example output line: report_v1.pdf report_v2.pdf report_final.pdf

### Example Outputs
Example 1:
```text
f0.txt f5.txt
f1.txt f3.txt
f2.txt f4.txt
```
Example 2:
```text
f0.txt f2.txt
f1.txt f3.txt
f4.txt f8.txt
f5.txt f6.txt f9.txt
```
Example 3:
```text
f3.txt f4.txt
```

## Tags
hashing, implementation, easy
