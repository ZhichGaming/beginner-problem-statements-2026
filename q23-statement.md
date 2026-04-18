## Challenge Name
Bracket Validator

## Description
You're building a code linter that needs to validate whether brackets in source code are properly matched and nested. Given a string containing various types of brackets, determine if all brackets are correctly paired and nested.

The brackets to check are: `()`, `[]`, `{}`, `<>`.

A string is valid if:
1. Every opening bracket has a corresponding closing bracket of the same type
2. Brackets are closed in the correct order (innermost first)
3. No closing bracket appears before its matching opening bracket

## Problem Statement
Given a string containing various types of brackets, determine if all brackets are correctly paired and nested.

## Input Format
Line 1: An integer N (number of test cases)
Next N lines: A string containing brackets and other characters

### Example Inputs
Example 1:
```text
2
[<>]{}()
{[(])}
```
Example 2:
```text
5
{[(])}
{[(])}
((())

hello(world)
```
Example 3:
```text
3
{[(])}

<div>[a]</div>
```

## Constraints
- Difficulty: Medium
- Use an algorithm appropriate for competitive programming constraints.
- Prefer iterative and standard-library-only solutions for HackerRank compatibility.

## Output Format
Print the required result exactly as specified by the challenge. Example output line: VALID

### Example Outputs
Example 1:
```text
VALID
INVALID
```
Example 2:
```text
INVALID
INVALID
INVALID
VALID
VALID
```
Example 3:
```text
INVALID
VALID
VALID
```

## Tags
stack, parsing, validation, medium
