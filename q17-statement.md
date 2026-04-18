## Challenge Name
Espresso or Depresso?

## Description
It's the morning of your Calculus revision class and you've gotten no sleep (not good!). You need your coffee fix to perform even semi-functionally, but the line at local coffee shop down the corner is chaotic! There are N coffee machines, each taking a different time to brew a cup and you want C cups for you and your friends. You can use multiple machines in parallel.

You want to get exactly C cups as fast as possible, but if you wait too long you'll miss your class and your R-score will drop.

## Problem Statement
It's the morning of your Calculus revision class and you've gotten no sleep (not good!).

## Input Format
The first line contains three integers `N C T`:

- `N` = number of coffee machines
- `C` = number of cups needed
- `T` = maximum minutes Jerry can wait before class

The second line contains `N` space-separated integers `ti`, where `ti` is the time (in minutes) for machine `i` to brew one cup.

### Example Inputs
Example 1:
```text
3 25 37
6 6 9
```
Example 2:
```text
4 15 17
5 9 9 1
```
Example 3:
```text
4 6 26
7 7 2 5
```

## Constraints
- Difficulty: Medium
- Use an algorithm appropriate for competitive programming constraints.
- Prefer iterative and standard-library-only solutions for HackerRank compatibility.

## Output Format
Return the minimum time needed to produce exactly `C` cups using machines in parallel.

If this minimum time is greater than `T`, print `Depresso`.

### Example Outputs
Example 1:
```text
Depresso
```
Example 2:
```text
11
```
Example 3:
```text
7
```

## Tags
binary-search, math, medium
