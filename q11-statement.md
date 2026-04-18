## Challenge Name
Strong or Weak Password?

## Description
A website has some funny rules to follow when making a password.
The password must:
- Contain at least 10 characters but less than or equal to 16 characters, and also cannot contain exactly 13 characters
- Contain at least one digit
- Contain both uppercase and lowercase letters
- Contain the special character @ or $
- Not be a palindrome

## Problem Statement
Your job is to help the website determine whether or not the password is valid.

## Input Format
First line: A string that represents the password you must analyze

### Example Inputs
Example 1:
```text
Abcdefghij1@
```
Example 2:
```text
$2racecar2$
```

## Constraints
- Difficulty: Easy
- Use an algorithm appropriate for competitive programming constraints.
- Prefer iterative and standard-library-only solutions for HackerRank compatibility.

## Output Format
For each sampled value of t, compute and print kappa(t)

### Example Outputs
Example 1:
```text
Strong Password
```
Example 2:
```text
Weak Password
```

## Tags
easy
