## Challenge Name
Inverse Power Rule

## Description
It's almost summer vacation, but it's also almost finals week. To help prepare for your calculus final, write a program that will, given the integrand, find the antiderivative using the inverse power rule. Note: All functions are polynomials but not all of them will use the same variable.

## Problem Statement
To help prepare for your calculus final, write a program that will, given the integrand, find the antiderivative using the inverse power rule.

## Input Format
One line containing a single monomial in the form `a*x^n` (or equivalent formatting such as `t^(5/2)`).

You may assume `n != -1`.

### Example Inputs
Example 1:
```text
2t^(3/2)
```
Example 2:
```text
-2x^3
```
Example 3:
```text
3t^(2/2)
```

## Constraints
- Difficulty: Medium
- Use an algorithm appropriate for competitive programming constraints.
- Prefer iterative and standard-library-only solutions for HackerRank compatibility.

## Output Format
Print the antiderivative using the inverse power rule:

`∫ a*x^n dx = (a/(n+1)) * x^(n+1)`.

Use simplified rational coefficients when needed.

### Example Outputs
Example 1:
```text
4/5t^(5/2)
```
Example 2:
```text
-1/2x^4
```
Example 3:
```text
3/2t^2
```

## Tags
math, parsing, algebra, medium
