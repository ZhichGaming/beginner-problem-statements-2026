## Challenge Name
Binary Tree Level Sum

## Description
You're designing a visualization for a decision tree in your ML project. Each node has a value, and you need to calculate the sum of all node values at each level of the tree. The tree is given in level-order format.

## Problem Statement
Each node has a value, and you need to calculate the sum of all node values at each level of the tree.

## Input Format
Line 1: An integer N (number of nodes)
Line 2: N integers representing the level-order traversal of the tree (use -1 for null nodes)

### Example Inputs
Example 1:
```text
6
5 13 6 13 -1 20
```
Example 2:
```text
15
6 11 -1 2 2 12 13 11 18 18 8 -1 5 -1 -1
```
Example 3:
```text
12
3 14 -1 9 5 17 9 13 0 13 2 -1
```

## Constraints
- Difficulty: Medium
- Use an algorithm appropriate for competitive programming constraints.
- Prefer iterative and standard-library-only solutions for HackerRank compatibility.

## Output Format
Print the required result exactly as specified by the challenge. Example output line: 3 29 22

### Example Outputs
Example 1:
```text
5 19 33
```
Example 2:
```text
6 11 4 55
```
Example 3:
```text
3 14 14 28
```

## Tags
binary-tree, bfs, medium
