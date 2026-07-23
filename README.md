# Longest Valid Parentheses

## Problem Statement

Given a string containing only '(' and ')', return the length of the longest valid (well-formed) parentheses substring.

## Examples

### Example 1

Input:

```
(()
```

Output:

```
2
```

### Example 2

Input:

```
)()())
```

Output:

```
4
```

### Example 3

Input:

```

```

Output:

```
0
```

## Approach

This solution uses a Stack.

- Push `-1` initially.
- Push indices of '('.
- For ')', pop the stack.
- If stack becomes empty, push current index.
- Otherwise calculate current valid substring length.

## Time Complexity

```
O(n)
```

## Space Complexity

```
O(n)
```

## Language

Java