## Challenge Name
Alien Dictionary

## Description
A stack of alien vocabulary cards was found after a crash landing. The words are already sorted according to the aliens' alphabet, but nobody remembers what that alphabet looks like. Recover the lexicographically smallest valid ordering before the exam bell rings.

## Problem Statement
Given a list of words sorted lexicographically by an alien language's rules, derive the order of its alphabet. Return the lexicographically smallest valid ordering, or "" if a contradiction exists.

## Input Format
The first line contains an integer `N`, the number of words.

The next `N` lines each contain one lowercase word.

The words are already sorted according to the alien alphabet.

### Example Inputs
Example 1:
```text
5
wrt
wrf
er
ett
rftt
```
Example 2:
```text
4
za
zb
ca
cb
```
Example 3:
```text
1
hello
```

## Output Format
Print the lexicographically smallest valid ordering of the distinct letters that appear in the words.

If multiple valid orderings exist, choose the one that is smallest in normal string lexicographic order.

If no ordering exists, print an empty line.

### Example Outputs
Example 1:
```text
wertf
```
Example 2:
```text
abzc
```
Example 3:
```text
ehlo
```

## Tags
graph, topological-sort, hard
