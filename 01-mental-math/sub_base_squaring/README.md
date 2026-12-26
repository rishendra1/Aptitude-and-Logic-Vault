---
title: "Sub-Base Squaring and Numbers Ending in 5"
section: mental-math
difficulty: easy
time_saved: "8 to 15 seconds per square"
tags: [mental-math, squaring, sub-base]
---

# Sub-Base Squaring and Numbers Ending in 5

> [Back to Mental Math](../README.md) | [Vault Home](../../README.md)

> **Core Idea:** Anchor numbers near 50 at `25 + d`, anchor numbers near 100 at `n + d`, and append `d^2` across two digits.

## Anchor Selection Table

```text
Range        Method          Left Half        Right Half (2 digits)
-----        ------          ---------        ---------------------
30 to 70     Sub-base 50     25 + (n - 50)    (n - 50)^2
75 to 125    Base 100        n + (n - 100)    (n - 100)^2
Ends in 5    k5 rule         k * (k + 1)      Always 25
```

## Worked Examples

- $54^2$: $d = +4 \rightarrow (25+4) \mid 16 =$ **`2916`**.
- $47^2$: $d = -3 \rightarrow (25-3) \mid 09 =$ **`2209`**.
- $93^2$: $d = -7 \rightarrow (93-7) \mid 49 =$ **`8649`**.
- $85^2$: $8 \times 9 = 72$, append `25` $=$ **`7225`**.

## Practice Set

1. $53^2$
2. $62^2$
3. $115^2$

<details>
<summary>Check Answers</summary>

1. `2809`
2. `3844`
3. `13225`

</details>
