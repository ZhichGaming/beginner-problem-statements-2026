## Challenge Name
Buy some time!

## Description
MariHacks is under attack. A rogue AI has spawned at the edge of the server room and is attempting to reach the central mainframe. As the lead security engineer, you have milliseconds to react — you can deploy up to 3 emergency firewalls anywhere in the room to slow it down.
The server room is represented as an N × M grid:
Symbol          Meaning
  S    Rogue AI starting position
  E    Central mainframe (target)
  #    Existing blocked rack / wall
  .          Open corridor
The rogue AI moves optimally — always taking the shortest path to E, moving in 4 directions (up, down, left, right), 1 step per move.
You may place up to K additional walls on any "." cells before the AI starts moving. You cannot place walls on S or E.
Your goal: place walls to maximize the number of steps the AI must take. Output that number. If you can fully block the AI (no path remains), output -1.

## Problem Statement
Your goal: place walls to maximize the number of steps the AI must take.

## Input Format
N M K
N lines of M characters, then K = number of walls you can place

### Example Inputs
Example 1:
```text
4 3 0
S.#
#..
...
..E
```
Example 2:
```text
4 6 0
S..#.#
.#.#..
.#...#
#....E
```
Example 3:
```text
5 6 1
S.....
..#...
.....#
#....#
...#.E
```

## Constraints
- Difficulty: Hard
- Use an algorithm appropriate for competitive programming constraints.
- Prefer iterative and standard-library-only solutions for HackerRank compatibility.

## Output Format
Print the required result exactly as specified by the challenge. Example output line: 9

### Example Outputs
Example 1:
```text
5
```
Example 2:
```text
8
```
Example 3:
```text
-1
```

## Tags
bfs, backtracking, optimization, hard
