## Challenge Name
Navigation Algorithm

## Description
After experiencing a hellishly difficult pop quiz and a diabolically long assignment, the weekend has arrived and you are taking a well-deserved break at the library to further your general knowledge, as the intellectual you are. You decide to drive to the local library but as you set the GPS destination, you wonder: "How do navigation systems determine the fastest path?" 

Instead of going out, you decide to reimplement the navigation algorithm.

## Problem Statement
You decide to drive to the local library but as you set the GPS destination, you wonder: "How do navigation systems determine the fastest path?" 

Instead of going out, you decide to reimplement the navigation algorithm.

## Input Format
The first line contains two integers N and M, where N is the number of locations (nodes) and M is the number of roads (edges).

The next M lines each contain three values u v w, representing a road from location u to location v with travel time w. Roads are bidirectional.

The final line contains two integers S and T, representing the starting location and the destination.

### Example Inputs
Example 1:
```text
3 5
1 2 9
2 3 7
3 1 5
1 3 7
1 2 7
1 3
```
Example 2:
```text
3 3
1 2 4
2 3 9
3 1 4
1 3
```
Example 3:
```text
6 5
1 2 5
2 3 5
3 4 8
4 5 4
5 6 6
1 6
```

## Constraints
- Difficulty: Medium
- Use an algorithm appropriate for competitive programming constraints.
- Prefer iterative and standard-library-only solutions for HackerRank compatibility.

## Output Format
Output a single integer: the minimum travel time required to go from S to T. If it is impossible to reach the destination, output -1.

### Example Outputs
Example 1:
```text
5
```
Example 2:
```text
4
```
Example 3:
```text
28
```

## Tags
graph, dijkstra, shortest-path, medium
