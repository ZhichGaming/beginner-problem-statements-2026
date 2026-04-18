## Challenge Name
Campus Navigation System

## Description
You're building a navigation app for your campus. The campus is represented as a graph where buildings are nodes and walkways are weighted edges (weights represent walking time in minutes). Implement Dijkstra's algorithm to find the shortest path from your dorm to the exam hall.

## Problem Statement
Implement Dijkstra's algorithm to find the shortest path from your dorm to the exam hall.

## Input Format
Line 1: Three integers N (number of buildings), M (number of walkways), and Q (number of queries)
Line 2: N building names (space-separated)
Next M lines: Each contains "building1 building2 time" representing a bidirectional walkway
Next Q lines: Each contains "start_building end_building" for queries

### Example Inputs
Example 1:
```text
3 3 1
Dorm Lab Cafe
Dorm Lab 2
Lab Cafe 2
Cafe Lab 4
Dorm Cafe
```
Example 2:
```text
3 5 1
Dorm Lab Cafe
Dorm Lab 5
Lab Cafe 9
Cafe Lab 5
Cafe Dorm 10
Cafe Lab 2
Cafe Lab
```
Example 3:
```text
4 5 3
Dorm Lab Cafe Gym
Dorm Lab 5
Lab Cafe 7
Cafe Gym 8
Dorm Cafe 8
Gym Dorm 5
Cafe Dorm
Cafe Dorm
Dorm Gym
```

## Constraints
- Difficulty: Hard
- Use an algorithm appropriate for competitive programming constraints.
- Prefer iterative and standard-library-only solutions for HackerRank compatibility.

## Output Format
Print the required result exactly as specified by the challenge. Example output line: 13 Dorm Library ExamHall

### Example Outputs
Example 1:
```text
4 Dorm Lab Cafe
```
Example 2:
```text
2 Cafe Lab
```
Example 3:
```text
8 Cafe Dorm
8 Cafe Dorm
5 Dorm Gym
```

## Tags
graph, dijkstra, shortest-path, hard
