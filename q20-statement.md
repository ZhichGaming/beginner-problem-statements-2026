## Challenge Name
Social Network Clusters

## Description
You're analyzing a social network for your data science project. Given a list of friendships, determine how many separate friend groups (clusters) exist. Two people are in the same group if they're friends directly or through mutual friends.

## Problem Statement
Given a list of friendships, determine how many separate friend groups (clusters) exist.

## Input Format
Line 1: Two integers N (number of people) and M (number of friendships)
Line 2: N names of people (space-separated)
Next M lines: Each contains two names representing a friendship

### Example Inputs
Example 1:
```text
2 0
U0 U1
```
Example 2:
```text
8 2
U0 U1 U2 U3 U4 U5 U6 U7
U5 U1
U6 U3
```
Example 3:
```text
5 4
U0 U1 U2 U3 U4
U2 U1
U4 U3
U0 U3
U0 U1
```

## Constraints
- Difficulty: Medium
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
6
```
Example 3:
```text
1
```

## Tags
union-find, graph, medium
