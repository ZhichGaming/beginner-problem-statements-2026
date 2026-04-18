## Challenge Name
Sabotaging

## Description
A hackathon has N teams, each team arranged in a circle. A saboteur has infiltrated each team — they are trying to make the team lose. Every team member is either Loyal or a Saboteur.
At the end of the hackathon, each person makes one statement about the person sitting to their left:

"G" (Good) → "the person to my left is Loyal"
"S" (Saboteur) → "the person to my left is a Saboteur"

Loyal members always tell the truth. Saboteurs always lie.
Given the N statements made around the circle, your job is to determine all possible assignments of Loyal/Saboteur that are consistent with the statements — or report that something fishy is going on and the statements are impossible.

## Problem Statement
Given the N statements made around the circle, your job is to determine all possible assignments of Loyal/Saboteur that are consistent with the statements — or report that something fishy is going on and the statements are impossible.

## Input Format
First line: integer N
Second line: N space-separated characters, each either G or S

### Example Inputs
Example 1:
```text
8
S G G S S S S S
```
Example 2:
```text
6
S G S S G S
```
Example 3:
```text
4
G S G G
```

## Constraints
- Difficulty: Hard
- Use an algorithm appropriate for competitive programming constraints.
- Prefer iterative and standard-library-only solutions for HackerRank compatibility.

## Output Format
If no valid assignment exists:
    "IMPOSSIBLE"
If valid assignments exist:
    Print each valid assignment on its own line, as N space-separated
    characters (L for Loyal, S for Saboteur), in order around the circle.

### Example Outputs
Example 1:
```text
S S L L L L S L
```
Example 2:
```text
S L L S S L
```
Example 3:
```text
L S L L
```

## Tags
logic, brute-force, hard
