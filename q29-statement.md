## Challenge Name
Curvature

## Description
In vector calculus, the curvature of a parametric curve
r(t)=(x(t),y(t),z(t))\mathbf{r}(t) = (x(t), y(t), z(t))r(t)=(x(t),y(t),z(t))
is defined as
κ(t)=||derivative of r cross product of second derivative of r||/||derivative of r||^3
Curvature measures how sharply a curve bends at a point.
Write a program that numerically approximates the curvature of a curve at multiple points over a given interval.

## Problem Statement
Write a program that numerically approximates the curvature of a curve at multiple points over a given interval.

## Input Format
Your program should accept:
x(t)
y(t)
z(t)
a b
N

Where:
x(t), y(t), z(t) define the parametric curve
[a, b] is the interval of t
N is the number of sample points

### Example Inputs
Example 1:
```text
0
2*t
t^2
0 3
6
```
Example 2:
```text
t
t^2
sin(t)
0 3
3
```
Example 3:
```text
t^2
t
cos(t)
0 3
5
```

## Constraints
- Difficulty: Hard
- Use an algorithm appropriate for competitive programming constraints.
- Prefer iterative and standard-library-only solutions for HackerRank compatibility.

## Output Format
For each sampled value of t, compute and print kappa(t)

### Example Outputs
Example 1:
```text
t = 0.00   kappa = 0.5000
t = 0.60   kappa = 0.3153
t = 1.20   kappa = 0.1312
t = 1.80   kappa = 0.0573
t = 2.40   kappa = 0.0284
t = 3.00   kappa = 0.0158
```
Example 2:
```text
t = 0.00   kappa = 1.0000
t = 1.50   kappa = 0.1216
t = 3.00   kappa = 0.0098
```
Example 3:
```text
t = 0.00   kappa = 2.2361
t = 0.75   kappa = 0.2998
t = 1.50   kappa = 0.0735
t = 2.25   kappa = 0.0476
t = 3.00   kappa = 0.0293
```

## Tags
math, calculus, numerical-methods, hard
