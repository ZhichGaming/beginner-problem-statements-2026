## Challenge Name
Jerry Late for Class

## Description
Jerry is late for class (not so honorable)! He must walk through the campus from his dorm to class. The campus has rectangular buildings, each represented by coordinates (x1, y1, x2, y2). He cannot walk through buildings. Find the shortest Manhattan distance from start to end if he only walks along open grid squares.

## Problem Statement
Find the shortest Manhattan distance from start to end if he only walks along open grid squares.

## Input Format
First line contains X and Y, the width and the height of the campus, followed by XS, YS, XE, YE separated by spaces.
Then, we have B, which is number of buildings followed by B lines of building locations in the format: X1 Y1 X2 Y2.

Movement is allowed only in the four cardinal directions (up, down, left, right), one grid square per step.
Coordinates are 0-indexed. A building rectangle blocks all cells with `x1 <= x <= x2` and `y1 <= y <= y2`.

### Example Inputs
Example 1:
```text
4 5
0 0 3 4
2
1 2 1 3
2 3 2 3
```
Example 2:
```text
8 5
0 0 7 4
2
3 3 4 3
5 1 6 1
```
Example 3:
```text
6 6
0 0 5 5
0
```

## Constraints
- Difficulty: Medium
- Use an algorithm appropriate for competitive programming constraints.
- Prefer iterative and standard-library-only solutions for HackerRank compatibility.

## Output Format
Minimum number of steps to reach class, or `No` if impossible.

### Example Outputs
Example 1:
```text
7
```
Example 2:
```text
11
```
Example 3:
```text
10
```

## Tags
bfs, grid, shortest-path, medium
